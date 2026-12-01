# Automatic updates to cPanel

Once this is set up, every change merged into `main` goes live by itself in about 10 minutes.
GitHub tests the app, builds it, uploads only the files that changed to your cPanel, and restarts the app.

Do the **first install by hand** (DEPLOY-CPANEL.md) before setting this up, so you know the app runs on your host.

The FTP login below only lets someone change files in the app's folder. It is **not** the database password,
and it can't read Trifold's data. The database connection strings still live only in cPanel and Supabase.

---

## 1. Create an FTP account for the app folder only (cPanel)

1. In cPanel, open **FTP Accounts**.
2. Fill in:
   - **Log in**: `deploy` (cPanel shows the full name, like `deploy@trifoldglobal.com`)
   - **Password**: click **Generate** and copy it somewhere safe for the next step
   - **Directory**: `trifold-app` (delete anything else cPanel suggests, so it is exactly the app folder)
   - **Quota**: Unlimited
3. Click **Create FTP Account**.
4. Under **Special FTP Accounts** or **Configure FTP Client**, note the **FTP server** name
   (usually `ftp.trifoldglobal.com`, or your server's host name).

## 2. Save the login as GitHub secrets

In the GitHub repository: **Settings → Secrets and variables → Actions → New repository secret**. Add three:

| Name | Value |
|---|---|
| `FTP_SERVER` | the FTP server name, e.g. `ftp.trifoldglobal.com` (no `ftp://`) |
| `FTP_USERNAME` | the full log in, e.g. `deploy@trifoldglobal.com` |
| `FTP_PASSWORD` | the password from step 1 |

GitHub keeps secrets hidden. Nobody can read them back, not even you.

## 3. Try it

In the **Actions** tab, open **Build cPanel package** and click **Run workflow** (branch `main`).
The first upload sends every file, so it can take 10 to 20 minutes. After that, only changes are sent.
When it shows a green tick, open https://stock.trifoldglobal.com.

---

## Day to day

- Merge a change into `main`. That's it. Check the **Actions** tab for a green tick.
- If a run's summary says **"The database may have changed"**, open the cPanel Terminal, enter the app's
  virtual environment (the `source ...` command from Setup Node.js App), run `node setup-database.js`,
  then click **Restart** in Setup Node.js App. It's safe to run even if nothing changed.
- If a run fails at the upload step, the site keeps running the previous version. Check the three secrets and that
  the FTP account still exists. If your host doesn't support secure FTP (FTPS), tell your developer.

To turn automatic updates off, delete the `FTP_SERVER` secret. Builds keep working and you can update by hand again.
