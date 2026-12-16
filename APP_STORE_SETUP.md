# Brew Studio — GitHub + Codemagic -> App Store Guide (No Mac Needed)

## Step 1: Upload Files to GitHub
1. Create a new repository on GitHub (e.g., `brew-studio-ios`).
2. Extract `brew_studio_appstore_deploy.zip` on your computer.
3. Upload all extracted files (`www/`, `capacitor.config.json`, `package.json`, `codemagic.yaml`, `.gitignore`, `APP_STORE_SETUP.md`) to your GitHub repo:
   - **Web UI:** Click **Add file -> Upload files** and drag the extracted contents in, then commit.
   - **Git CLI:**
     ```bash
     git init
     git add .
     git commit -m "Initial Brew Studio App Store build"
     git branch -M main
     git remote add origin https://github.com/<your-username>/brew-studio-ios.git
     git push -u origin main
     ```

## Step 2: Set Up App Store Connect (Apple Developer Account Required)
1. Go to **App Store Connect** -> **Users and Access** -> **Integrations** -> **App Store Connect API**.
2. Click **Generate API Key** (Role: **App Manager**). Download the `.p8` key file and note your **Key ID** and **Issuer ID**.
3. Go to **Apple Developer** -> **Certificates, Identifiers & Profiles** -> **Identifiers** -> register your Bundle ID (default: `com.brewstudio.app` — if you change it, update `appId` in `capacitor.config.json` and `bundle_identifier` / `BUNDLE_ID` in `codemagic.yaml`).
4. In **App Store Connect** -> **Apps** -> **+** -> **New App**, create your iOS app with that Bundle ID and note its numeric **Apple ID** (found under **App Information**).

## Step 3: Connect GitHub to Codemagic & Deploy
1. Sign up at **codemagic.io** with your GitHub account (free tier includes 250 Mac mini M2 minutes/month).
2. In Codemagic **User Settings -> Integrations -> Developer Portal (App Store Connect)**, click **Connect**, name the integration `codemagic`, and upload your `.p8` key, **Key ID**, and **Issuer ID**.
3. Click **Add application** -> select your `brew-studio-ios` GitHub repo -> choose **Select workflow from codemagic.yaml**.
4. In the workflow's **Environment variables**, add `APP_STORE_APPLE_ID` set to your numeric Apple ID from Step 2.4.
5. Click **Start new build** (select `ios-appstore`). Codemagic will:
   - Generate the iOS project and configure all Bluetooth/Local Network `Info.plist` permissions automatically
   - Fetch your Apple distribution certificate & provisioning profile
   - Build the signed `.ipa` and upload it directly to **TestFlight**

## Step 4: Submit for App Store Review
1. Open **App Store Connect -> TestFlight** to test the build on your iPhone/iPad.
2. When ready, go to the **App Store** tab, add screenshots, Privacy Policy URL, 18+ age rating, and a note telling Apple Reviewers to tap **Sim Mode** in the **Connect** modal to test without hardware, then click **Submit to App Store Review**.
