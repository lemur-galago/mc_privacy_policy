# Privacy Policy

**English** · [Русский](README.ru.md)

**Application:** Mobile lsFusion client (`org.lsfusion.mobileclient`)<br>
**Effective Date:** December 9, 2026

## 1. General Provisions and Allocation of Roles

The publisher of the application is `galago.by` ("Developer", "Publisher"). The Developer provides the Mobile lsFusion client application (the "App") free of charge on an "as is" basis. This Privacy Policy describes what data is processed when using the App, for what purposes it is used, and to whom it is transmitted.

The App is a universal mobile client for connecting to business solutions built on the [lsFusion](https://lsfusion.org/) platform. Independent parties are involved in the operation of the App:

* **App Publisher (`galago.by`):** Develops and publishes the client software, does not maintain a centralized user database, and does not control the content or business logic of connected servers.
* **Connected Server Operator:** The preconfigured demonstration server (`https://demo.lsfusion.org/mycompany/`) is operated by the author of the [lsFusion](https://lsfusion.org/) platform. When connecting to an organization's production server, system administration and data processing practices are governed by the administrator and owner of that respective server.

## 2. Data Processed and Transmitted

The Publisher does not sell or rent user data. When interacting with a business application, the mobile client transmits data to the lsFusion server configured in the App settings. Firebase processes technical information to deliver push notifications. When scanning with the camera, Google ML Kit transmits technical information to Google for diagnostics and scanner performance evaluation.

* **Login Credentials (User ID):** The App does not provide new account registration. Users sign in using an existing account on the selected lsFusion server. The username and password entered in the native App interface are transmitted directly to the specified server for authentication and session maintenance.
* **Device and Push Notification Identifiers:**
    * The App uses Firebase Cloud Messaging (FCM) to deliver push notifications. Upon sign-in, the App requests an FCM registration token even when notifications are disabled. The token is available to the connected web application via `getAppInfo()` if it has been obtained, notifications are enabled in the client settings, and notifications are permitted by the operating system.
    * To support push messaging services, an internal Firebase Installation ID is used by Firebase.
    * The mobile client generates its own installation identifier, which the connected web application may retrieve via `getAppInfo()`.
* **Photos Taken Within the App:** Upon request from a connected business application (for example, to attach a product photo to a document), the user may capture an image using the device camera. The purpose of the image is determined by the selected business application; the photo is passed to the web application or uploaded directly to the configured lsFusion server.
* **Barcode Scanning:** A barcode may be scanned using the device camera or a hardware scanner. Depending on the command from the business application, the recognized result is returned to the web application or sent directly to the configured lsFusion server. When scanning with the camera, the bundled Google ML Kit Barcode Scanning library recognizes the barcode locally on the device, while Google ML Kit transmits technical information to Google, including an SDK installation identifier, processing time, and error codes. Camera frames and recognized barcode values are not sent to Google by the SDK.
* **Technical Terminal Information:** Basic technical device parameters (such as terminal model, OS version, and client version) may be transmitted to the connected lsFusion server to ensure proper interface rendering and operation.
* **Local Storage and Backup:** Connection settings (server URL, interface preferences) and web session data are stored locally in device memory and may be included in Android system backups in accordance with your device settings.

## 3. Server Connections and Data Transmission Security

The App supports connections to lsFusion servers over both HTTPS and HTTP protocols (including connections via a local IP address or internal domain name on an organization's local network).

When connecting over HTTPS, communication with the server is protected using TLS. When connecting over HTTP, credentials and operational data are transmitted without transport encryption, including within an organization's local network. Using HTTPS exclusively is strongly recommended on public and untrusted networks.

On Android 17 and later, the App may request local network access permission during sign-in or server address verification if the configured server resides on a local network.

## 4. Third-Party Services and Web Content

When interacting with a connected lsFusion server, the primary user interface is rendered inside a WebView component and served by the connected server. The Publisher has no control over the privacy policies, cookies, or data processing practices of such servers.

For push notification delivery (Firebase Cloud Messaging) and local barcode scanning (Google ML Kit), the App relies on Google Play Services / Firebase components, where the processing of technical identifiers and diagnostic metrics is governed by the [Google Privacy Policy](https://policies.google.com/privacy).

## 5. Data Retention and Deletion

* **Local Data on the Device:** You may delete stored settings, cache, and session data at any time by clearing the App's storage in Android settings or by uninstalling the App from your device.
* **Data on the Connected Server:** Uninstalling the App from your device does not delete data stored on the server. Retention periods and deletion procedures for user accounts, uploaded photos, and business documents are determined by the operator of the respective lsFusion server — please contact your system administrator regarding such requests.
* **Google / Firebase Technical Identifiers:** Retention and deletion of diagnostic metrics and Firebase identifiers are governed by Google's policies and the Google Privacy Policy.
* **Inquiries to the Publisher:** For questions regarding the App and client-side data handling, you may contact the Developer via email at [support@luxsoft.by](mailto:support@luxsoft.by).

## 6. Children's Privacy

The App is intended for corporate and professional use and is not directed at children (including individuals under the age of 13 or any other age of digital consent established by applicable law). The Developer does not knowingly collect personal information from children. If you become aware that a child has provided personal information through the App, please contact the Developer at [support@luxsoft.by](mailto:support@luxsoft.by) so appropriate action can be taken.

## 7. Changes to This Privacy Policy

This Privacy Policy may be updated from time to time. The current version will always be posted on this page with an updated effective date.
