# Kukirin City phone app

Kukirin City is an installable Progressive Web App (PWA). It opens as a phone-sized app and can be added to an Android or iPhone home screen.

## Run a local preview

From the project folder, run:

    python -m http.server 8000 --directory outputs

Open http://localhost:8000 on that same computer. Opening index.html directly also shows the interface, but file previews do not support app installation or GPS permissions.

## Install on a phone

The app needs to be served from an HTTPS address for phone installation and GPS. Publish the contents of outputs/ to a trusted HTTPS static host, then:

- **Android:** open the HTTPS address in Chrome and choose **Install app** or **Add to Home screen**.
- **iPhone:** open the HTTPS address in Safari, tap **Share**, choose **Add to Home Screen**, then tap **Add**.

The app shell is cached for offline use after installation. GPS still needs phone location to be enabled.

## Publish from GitHub

This folder includes a GitHub Actions workflow for GitHub Pages. To publish it:

1. Create a GitHub repository for the app.
2. Upload the **contents** of this folder to the top level of the repository, including the `.github` folder and `.nojekyll` file.
3. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
4. Open **Actions** and wait for **Deploy Kukirin City to GitHub Pages** to finish.
5. Open `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/` on your phone and install it:
   - **Android:** Chrome menu → **Install app** or **Add to Home screen**.
   - **iPhone:** Safari **Share** → **Add to Home Screen**.

The workflow republishes the site whenever changes are pushed to the `main` branch. The repository and published site contain the app files, not personal ride data. Scooter details, ride history, and preferences remain in local browser storage on each device.

## Add your scooter and log a ride

Tap **Add your scooter** on the dashboard or open **Garage → Add your scooter**. Enter a nickname, model, listed range, and listed top speed.

For GPS tracking, tap **Start GPS ride**, review the location notice, then tap **Start tracking** and allow location access in the phone prompt. The dashboard shows live distance, speed, and ride time. Tap **Stop & save** to add the ride to Ride History.

GPS is requested only after you start a ride. Location points stay in memory while tracking and are not saved or uploaded. The saved local ride record contains date, distance, duration, and measured speed. Keep the app open during a ride; a phone browser may pause GPS in the background.

Scooters and ride history are stored in this browser on this device. Sample records are labeled demo data. There is no account sign-in or cloud sync.
