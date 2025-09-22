# WhatsApp Notification Extension for Paymenter
**Version 2.0.0**

> Automatically send transaction notifications and important activities directly to your **Admin** and **Customer** WhatsApp. This extension supports two modes: **External Gateway Mode** (easy & fast) and **Premium / Node.js Mode** (standalone & no monthly fees).

## ✨ Key Features
- **Internal Gateway**: No need to subscribe to an external gateway. You can now send notifications with an internal gateway. This gateway is permanent.
- **External Gateway**: .
- **Real-time Notifications**: Send instant notifications for every important activity like successful payments, new active services, help tickets, and more.
- **Dynamic Recipient Targeting**: An intelligent system that automatically sends notifications to the Admin, Customer (Buyer), or both.
- **Detailed & Professional Messages**: Message templates are rich with information and support multiple languages (Indonesian & English).
- **Multi-Admin Support**: Send notifications to more than one Admin number simultaneously.
- **Automatic Number Formatting**: Automatically corrects customer phone number format for indonesian numbers (`08...` to `62...`).

---

## ⚙️ Installation
The installation process is the same for both modes.

1. **Move the ZIP File**
    Move the downloaded `.zip` file into your Paymenter's `extensions/Others` directory.
    ```bash
    # Example:
    mv WhatsAppNotifications.zip /var/www/paymenter/extensions/Others
    cd /var/www/paymenter/extensions/Others
    ```

2. **Extract the Extension**
    Unzip the archive:
    ```bash
    unzip WhatsAppNotifications.zip
    ```

3. **Verify Structure**: Make sure your folder structure looks like this:
    ```
    /extensions/Others/
    └── 📁 WhatsAppNotifications/
        ├── 📄 WhatsAppNotifications.php
        ├── 📁 gateway/
        │   ├── 📄 index.js
        │   ├── 📄 config.json
        │   └── 📄 package.json
        └── 📁 resources/
            └── 📁 lang/
    ```
4. **(Optional but Recommended) Set Permissions**
    Set file ownership so it can be read by the web server.
    ```bash
    sudo chown -R www-data:www-data /var/www/paymenter/extensions/Others/WhatsAppNotifications
    ```
    > **Note**: Your web server user might be different (e.g., `apache`, `nginx`).

5. **Clean Up**
    You can now delete the ZIP file.
    ```bash
    rm WhatsAppNotifications.zip
    ```

---
## 🔧 Internal Gateway Configuration (Self Hosting)

This method gives you full control without gateway costs, but requires SSH access to the server and Node.js installation.

**Server Prerequisites:**
* **Node.js**: Version `20.x` or `22.x`.
* **PM2**: To run the Gateway in the background (`npm install -g pm2`).

**Gateway Setup:**
1. **Navigate to the Gateway Directory**: Open a terminal (SSH) and navigate to the `gateway` folder.
    ```bash
    cd /var/www/paymenter/extensions/Others/WhatsAppNotifications/gateway
    ```
2. **Install Dependencies**:
    ```bash
    npm install
    ```
3. **Pairing (Scan QR)**: Run the Gateway manually to show the QR code.
    ```bash
    npm run start
    ```
    - Scan the QR code that appears in the terminal using WhatsApp on your phone (**Settings > Linked devices**).
    - Wait until the connection is successful, then stop the process (`Ctrl + C`).

4. **Run in the Background**: Use PM2 to run the Gateway permanently.
    ```bash
    pm2 start index.js --name "whatsapp-bot"
    pm2 save
    pm2 startup
    ```

**Paymenter Configuration:**
1. **Gateway Host/IP**: Leave as `127.0.0.1` if Paymenter and the bot are running on the same server.
2. **Gateway Port**: Make sure this port is the same as in the `gateway/config.json` file (default: `3000`).
3. Fill in the **Admin Number**, **Footer Text**, and select the desired **Events**.
4. **Save**.

---

## 🔔 Notification List

| Event | Notification Description | Recipient |
| :--- | :--- | :--- |
| **User Created** | Notifies the admin that a new user has registered. | `Admin` |
| **User Updated** | Confirms to the customer & informs the admin that a profile has been changed. | `Admin & Buyer` |
| **Invoice Created** | Sends complete invoice details with the total and due date. | `Buyer` |
| **Invoice Paid** | Sends a detailed successful payment confirmation (similar to a receipt). | `Admin & Buyer` |
| **Invoice Updated** | Sends a notification if an invoice is canceled or changed by the admin. | `Admin & Buyer` |
| **Service Created** | Confirms that a new service has been created, complete with details. | `Admin & Buyer` |
| **Service Updated** | Notifies about a status change on a service (e.g., active, suspended). | `Admin & Buyer` |
| **Ticket Created** | Notifies the admin that a new help ticket has been submitted. | `Admin` |
| **Ticket Replied** | Sends the content of a ticket reply to the admin or customer. | `Admin & Buyer` |
| **Ticket Updated**| Notifies about a status change on a ticket (e.g., open, closed). | `Admin & Buyer` |

---

## 🤔 Troubleshooting / FAQ

* **Notifications are not being sent.**
    * **Gateway Mode**: Make sure the **API Key** and **Sender Number** are correct.
    * **Node.js Mode**: Ensure the gateway is running (`pm2 status whatsapp-bot`) and the **Host** and **Port** are correct.
    * Check the PM2 logs (`pm2 logs whatsapp-bot`) and Paymenter logs (`storage/logs/laravel.log`).

* **The bot often disconnects / shows a `Bad MAC` error.**
    * This is because the session is not synchronized. Stop the bot (`pm2 stop whatsapp-bot`), delete the `auth_info_baileys` folder inside the gateway directory, and repeat the QR code pairing steps.

* **I have changed the file, but there are no changes.**
    * Try running `php artisan cache:clear` in your Paymenter root directory.

---

## 📞 Contact & Support
If you encounter any issues or have further questions, please contact us via:

* **Email**: [info@oxyda.id](mailto:info@oxyda.id)
* **WhatsApp**: [085258688255](https://wa.me/6285258688255)
* **Website**: [Oxyda Store](lynk.id/oxyda)
* **Discord**: [Oxyda Discord](https://discord.gg/bKmj3x6t83)
