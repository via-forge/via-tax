# Via Tax

Via Tax reads the GST, TDS and income tax emails in your Gmail and shows what you have filed, what is due and when. It is for freelancers and small businesses in India.

You run it on your own computer. Your emails and tax details are saved there and aren't sent to anyone else.

**Use it at your own risk.** Via Tax can miss returns or show wrong dates. It isn't tax advice. Always check with the official portals or your CA.

## Install

You need [Docker](https://docs.docker.com/get-started/get-docker/) and about 2 GB of free disk space.

1. Run this:

   ```bash
   docker run -d --name via-tax --restart unless-stopped -p 127.0.0.1:3000:3000 -v via-tax:/data ghcr.io/via-forge/via-tax
   ```

   On a Mac with an Apple chip, add `--platform linux/amd64` after `docker run`.

2. Open <http://localhost:3000>. The setup page takes you through creating a free Google key, which lets Via Tax read your email.

   If your Google app is in **Testing**, also add every Gmail address that will sign in. See [Who can sign in](#who-can-sign-in).
3. Choose **Continue with Google**, and tick the box that lets Via Tax read your email.

Via Tax starts again by itself whenever Docker starts.

It checks your email by itself once a week, and when you open it more than a day after the last check. In **Settings**, under **Gmail checks**, you can choose every day, week or month, or only when you ask. If your computer was off when a check was due, it runs soon after Docker starts again. Automatic checks stop working if your Google app is in Testing, because Google ends access after 7 days. See [Who can sign in](#who-can-sign-in).

## Everyday commands

| To | Run |
| --- | --- |
| Stop it | `docker stop via-tax` |
| Start it again | `docker start via-tax` |
| See what went wrong | `docker logs --tail 30 via-tax` |
| Enter a different Google key | `docker exec via-tax via-tax reset-key` |

### Update

New versions are announced in [Releases](https://github.com/via-forge/via-tax/releases). To get an email about them, choose **Watch → Custom → Releases** at the top of this page.

Make a backup first, because an update can change the database. Then:

```bash
docker pull ghcr.io/via-forge/via-tax
docker stop via-tax
docker rm via-tax
```

Now run the command from **Install** again. Your data is kept in the `via-tax` volume.

### Back up

```bash
docker exec via-tax via-tax backup
docker cp via-tax:/tmp/backup.sql via-tax-backup.sql
```

The backup contains your tax details in readable form, so keep it private. It doesn't include your Google key.

### Restore

This replaces what is in Via Tax now. On a new computer, install Via Tax first.

```bash
docker cp via-tax-backup.sql via-tax:/tmp/restore.sql
docker exec via-tax via-tax restore
docker restart via-tax
```

On a new computer, also enter your Google key and sign in again to reconnect Gmail.

### Uninstall

This permanently deletes all of Via Tax's data. Your emails in Gmail aren't touched.

```bash
docker rm -f via-tax
docker volume rm via-tax
docker image rm ghcr.io/via-forge/via-tax
```

Then remove its access from your [Google account](https://myaccount.google.com/permissions), and delete the project in Google Cloud.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| `redirect_uri_mismatch` | The redirect address in Google must be exactly `http://localhost:3000/api/auth/callback/google`. |
| "Access blocked", or `access_denied` | Your Google app is in Testing, and this Gmail address isn't on its list. See [Who can sign in](#who-can-sign-in). |
| `client_user_mismatch` | Sign in with the same Google account that created the key. |
| Sign-in works but checking email fails | [Enable the Gmail API](https://console.cloud.google.com/apis/library/gmail.googleapis.com) in the key's project, wait a few minutes and check again. |
| Port 3000 is already in use | Run `docker rm via-tax`, then install with `-p 127.0.0.1:3001:3000 -e VIA_TAX_PORT=3001` in place of the `-p` part. Open <http://localhost:3001>. The setup page shows the matching redirect address. |
| You have to reconnect every week | Your Google app is in Testing. Publish it, as described in [Who can sign in](#who-can-sign-in). |

### Who can sign in

Open the [Audience page](https://console.cloud.google.com/auth/audience) in Google, with the project that has your key selected. If the publishing status is **Testing**, Google blocks everyone who isn't on the list, and that can include you. Do one of these:

- **Add the addresses.** Under **Test users**, click **Add users**, enter every Gmail address that will use Via Tax, and save. You can add up to 100. Google makes each person reconnect every 7 days.
- **Publish the app.** Click **Publish app**. Nobody has to be on the list, and the 7-day limit goes away. Google warns at sign-in that it hasn't verified the app. That is expected, because it is your own app. Continue only if the app name is the one you chose. If you signed in while it was in Testing, sign in again afterwards.

If the page doesn't show **Testing**, there is nothing to do.

### Without Personal mode

If Google doesn't offer you Personal mode:

1. In [Google Auth Platform](https://console.cloud.google.com/auth/overview), register an app with the audience **External**.
2. Under **Clients**, create a **Web application** client with the redirect address from the setup page, and enable the Gmail API.
3. The app starts in **Testing**, so add your Gmail addresses or publish it. See [Who can sign in](#who-can-sign-in).

## Get help

Open **Help** in Via Tax first: it covers sign-in and Google errors. If that doesn't solve it, [report a problem](https://github.com/via-forge/via-tax/issues). Say which step you were on and what the message said.

**Reports are public.** Never include your PAN, TAN, GSTIN, Google key, emails or a backup. Check logs and screenshots for them before you post.

## Security

- Via Tax is only reachable from your own computer. Keep `127.0.0.1` in the command, and don't put it on the internet.
- Your Google key and access are encrypted before they are saved. Everything else is readable by anyone who can use Docker on your computer, so lock it and encrypt its disk.

## Licence

Via Tax belongs to Via Forge. You may install and use Via Tax for your own tax records. You may not copy it for others, sell it, or publish it. The open-source packages inside it keep their own licences, listed in the image at `/app/THIRD_PARTY_LICENSES.txt`.
