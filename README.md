# Aalok Shukla’s profile card

## Open the page locally

1. Open the `avefold-profile-card` folder in File Explorer.
2. Double-click [index.html](./index.html) to open it in your browser.
3. After editing the file, save it and refresh the browser.

The page works offline in a modern browser with JavaScript enabled. All styles, scripts, and illustrations are in `index.html`. No package installation, build step, or backend is required.

## Optional local server

If your browser restricts clipboard access for local files, you can try running the page on localhost with Python 3.

1. Open the project folder in VS Code and select **Terminal → New Terminal**.
2. Run this command from the folder containing `index.html`.

   ```powershell
   python -m http.server 8000 --bind 127.0.0.1
   ```

3. Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser. Keep the terminal open while using the page.
4. Press **Ctrl+C** in the terminal to stop the server.

If port 8000 is busy, change it to 8001 in both the command and the browser address.

## Check the features

- **Theme** — Click the moon or sun icon to switch modes. The browser remembers your choice when local storage is available.
- **Download Contact** — Click the button and open `Aalok-Shukla.vcf` in a contacts app to preview the contact details.
- **Copy Email** — Click the button, look for “Email copied!” and paste into a text editor to verify the address. If the browser blocks copying, the page selects the address so you can copy it manually.
- **Mobile layout** — Narrow the browser window to check that the two buttons stack on small screens.
