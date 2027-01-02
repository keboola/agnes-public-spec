# Admin guide: workload identity for a Service app

Make this instance an issuer of short-lived identity tokens that name one hosted app, so an outside system can trust that app alone.

Audience: administrators.

An outside system such as Google can be told to trust one hosted app of this instance without
storing any key of its own. For that, the instance acts as an **issuer**: it keeps a signing key,
publishes the public half, and signs short-lived tokens that name one app by its own id. This page
covers the issuer. Super admins manage it in Instance settings, under **Workload identity**, or
with `agnes admin workload-identity`.

The card appears only while **Google service account for service accounts** is on in Instance
settings. An issuer that is already set up can always be managed and turned off.

## Set the issuer up

Nothing is public until you do. Before setup the discovery document and the key set answer 404 and
no token can be minted.

1. Open **Workload identity** and check the proposed issuer address, the public URL of this
   instance followed by the REST API. It must be an `https` address with no query
   string and no trailing slash. Change it if outside systems reach the instance under another
   address.
2. Choose **Set up**. The instance makes a signing key and only then publishes the documents.

`agnes admin workload-identity setup [--issuer URL]` does the same.

The issuer is stored once. It does not follow the address of a request, nor a later change of the
public URL: outside systems are configured against it, so changing it silently would break them.
The card warns when the issuer's host differs from the current public URL.

## What is published

- `<issuer>/.well-known/openid-configuration`, the discovery document.
- `<issuer>/jwks`, the key set: the public part of every published key.

Both are readable without signing in and cached for five minutes, so right after you publish or
retire a key the public address can still answer with the previous key set. **Download key set** on
the card always gives the keys as they are now, and so does `agnes admin workload-identity show
--json` (the `key_set` field). Use one of them for a key set you upload to an outside system.

## Turn the issuer off

**Turn off** makes both documents answer 404 and stops all minting. The keys are kept, so setting
up again publishes the same key. Outside systems that trust the issuer stop accepting its tokens
until you set it up again.

## Replace the signing key

Nothing rotates on its own. To replace the key, in this order:

1. **Publish next key.** The new key appears in the key set but does not sign yet.
2. Give the new key set to every outside system that trusts the issuer. Take it from **Download key
   set**, not from the public address, which can lag by five minutes.
3. **Check with Google** on the new key, or run `agnes admin workload-identity key check <key id>`.
   For each hosted app that reads BigQuery through the issuer, the server signs a trial token for the
   app with the new key and asks Google's token exchange whether it accepts it. Nothing changes, and
   no Google service account token is created. Each app gets one of four results:
   - **accepted**: Google accepts the new key for this app.
   - **refused**: Google accepts the current key but not the new one, so switching would refuse this
     app. Usually Google does not have the new key set yet.
   - **refused with the current key too**: Google refuses this app today for another reason, such as
     a missing grant. It does not hold up the switch.
   - **not checked**: Google could not be reached or did not answer within the time limit.

   The command exits 1 when the key cannot sign yet, so a script can stop there.
4. **Sign with this key** on the new key. The server runs the same check first and switches only
   when no app is refused or not checked; otherwise it changes nothing and lists the apps. Tokens are
   signed with the new key from the moment the switch succeeds.
5. **Retire** the old key, then give the key set to the outside systems once more. A system that
   holds an uploaded copy trusts the old key until it has the key set without it.

Until you retire the old key you can go back by choosing **Sign with this key** on it.

### When the switch is refused

A refused switch changes nothing and lists the apps under the keys. For an app shown as refused,
Google does not have the new key yet: give Google the key set from **Download key set** and try again
after a few minutes. An app shown as not checked means Google could not be reached; the switch is
refused then as well.

If someone else switched the signing key while your switch was being checked, your switch is refused
too, since it was checked against a key that no longer signs. Try again.

**Sign with this key anyway**, next to that list (or
`agnes admin workload-identity key switch <key id> --force`), switches without asking Google. Use it only when the current key must stop signing at once, for
example because it leaked: the apps Google does not accept the new key for are refused until Google
has the key set. The audit log records that the switch was forced.

### A signing key that cannot be read

If the stored signing key cannot be read with the current vault key, for example after a restore
with a different vault key, the issuer stops and says so. No new key is generated on its own: start
the server with the vault key the keys were stored under and the issuer works again.

If that vault key is lost for good, first check that every process of this server runs with the
vault key it is meant to have: a process started with a wrong key sees every stored secret as
unreadable. Then a super admin chooses **Discard keys** on the card, or runs
`agnes admin workload-identity key discard`. Every stored signing key that cannot be read is
deleted, and a key that can still be read is kept. If the key that signs is among the deleted ones,
the issuer signs with a new key: the issuer address stays, so the provider and the grants on the
outside system stay as they are, but an outside system that holds an uploaded copy of the key set
refuses this server until you give it the new one from **Download key set**. If a kept key is one
an outside system already holds, choose **Sign with this key** on it instead and nothing outside
has to change. The action is offered only while a stored key cannot be read, and it cannot be
undone. A vault key that is not a valid key at all is a different case: the action is refused,
nothing is discarded, and the server's vault key has to be corrected first.

## Read BigQuery as one app's own Google service account

With the issuer set up, a Service app can read a BigQuery passthrough table as a dedicated Google
service account that only that app may use. There is no Google key to store, and the Google
identity Agnes itself runs as needs no grant. The steps, in the order they are usually done:

1. **The instance admin** sets the issuer up (above). Copy the issuer address and download the key
   set. Each app that runs as the Service account shows its **Subject** on the account's page,
   `app:<app id>`, and who may deploy its code; copy the subject of the app that should read.
2. **The Google admin** enables the Security Token Service API and the IAM Credentials API in the
   project that will hold the pool, then creates a workload identity pool and an OIDC provider in
   it: issuer is the address from step 1, and the allowed audience is the default
   (`https://iam.googleapis.com/projects/<number>/locations/global/workloadIdentityPools/<pool>/providers/<provider>`).
   Upload the key set as the provider's JWKS; a provider accepts at most 8 uploaded keys. Then grant
   `roles/iam.workloadIdentityUser` on the dedicated Google service account to
   `principal://iam.googleapis.com/projects/<number>/locations/global/workloadIdentityPools/<pool>/subject/app:<app id>`,
   that one subject. An organization policy on `constraints/iam.workloadIdentityPoolProviders` can
   stop a provider from trusting an issuer; if creating the provider is refused, that is the first
   thing to check.
3. **The dedicated account** needs BigQuery Job User and Service Usage Consumer in the billing
   project, and read access to the view.
4. **The server** must reach `sts.googleapis.com` and `iamcredentials.googleapis.com`.
5. **The instance admin** enters the provider, in the form
   `projects/<number>/locations/global/workloadIdentityPools/<pool>/providers/<provider>`, on the
   Service account:

   *(Technical example omitted from the public copy.)*

   or in the **Google service account** dialogs of the account's page and People row menu. A
   provider needs a Google service account on the same account; clearing the Google service account
   clears the provider. Then give the account a data package with the view and the app's own tables,
   and switch the app to run as the account. A draft of an app cannot preview this, because a draft
   runs as its owner.
6. **Check one read** on the live app. The audit action an instance setting shows
   the app and that the read was federated; Google's logs show the dedicated account with the
   federated subject, an app id.

Without a provider the account keeps the earlier behaviour: Agnes impersonates the Google
service account with its own Google identity, which then needs the Service Account Token Creator
role on it.

### A view the instance itself cannot read

Registering a table still uses the Google identity Agnes itself runs as. When only the
dedicated account may read the view, that identity cannot see it, and Agnes reports this in
up to three places:

- Registering the view can answer with an error (`rebuild_failed`), or be accepted and fail in the
  background. The view is registered either way.
- `agnes admin register-table --dry-run` fails with "BigQuery access denied" and advises granting
  the service account, meaning the instance's own, `roles/bigquery.dataViewer` on the dataset.
- On Kubernetes, Tables shows the view as **Failed**, with Google's reason on
  hover. Elsewhere the view stays **Pending**.

None of this stops the app: its reads go to Google as the dedicated account and never use the
instance's own identity. Do not follow the advice to grant the instance's own identity read access
to the view; that is the grant the dedicated account exists to avoid. Judge by the read in step 6.

### What is refused

With a provider set, only a request made by the app that runs as the account reads. These are
refused with a message that says why, and nothing is then run as the instance's own Google identity:

- an access token created for the account, whoever holds it;
- a runtime token left over from an earlier app that had the same slug: a token names its app by
  id, so a new app never inherits the reads of a deleted one;
- a shared-data artifact or an app view;
- a second app that runs as the same account: it has its own subject, so Google refuses it until
  you grant it on purpose;
- a request whose exchange Google refuses, for example because the grant, the provider or the
  uploaded key set is missing or out of date. After a refusal Agnes asks Google again 30
  seconds later, so a fix on the Google side shows within that time.

### Cut the trust off

The customer's Google admin can end it without Agnes: remove the grant to the subject, delete
the provider's uploaded key, or delete the provider. The next read is refused. A credential already
issued lives for up to one hour. On the Agnes side, turn the issuer off, or clear the Google
service account on the Service account. Clearing only the provider does not end it: the account
goes back to the earlier behaviour, where Agnes impersonates the Google service account with
its own Google identity.

## What to tell your security team

- This server holds a long-lived signing key, encrypted at rest in its database.
- Whoever controls the server, its database or its backups, and every instance admin, can mint a
  token for any app that an outside system trusts through this issuer.
- A stolen copy of the key works from anywhere until the outside system removes the key or the
  trust that points at it.
- The grant on the dedicated Google service account names one app of one instance, and the shared
  instance identity holds none, so nothing else that holds that identity can read the view.
- Whoever may deploy the app's code, and whoever holds its runtime token, can read through
  Agnes whatever the app can read.
- An identity token lives for 10 minutes. After an exchange the Google credential lives for up to
  one hour.
- Reads are recorded in the Agnes audit log on a best-effort basis, and in Google's logs under
  the dedicated account with the federated subject, an app id.
