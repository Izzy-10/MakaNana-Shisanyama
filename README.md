[README.md](https://github.com/user-attachments/files/36749917/README.md)
# Maka Nana Shisanyama: Firebase setup

Customers order. Orders go to the Maka Nana portal. Only Maka Nana staff confirm payment, mark done or cancel.

## Files
- `public/index.html`: the customer website (English and isiZulu) with the staff portal.
- `public/driver.html`: the driver portal and dispatch board.
- `firestore.rules`: security rules. Publish them in Firebase > Firestore > Rules.

## Deploy
```
firebase login
firebase use africa-south1
firebase deploy --only hosting,firestore:rules
```
Or upload the `public` folder to your host (cPanel `public_html`).

## Staff emails
Set the same emails in `ADMIN_EMAILS` (index.html and driver.html) and in `firestore.rules`.

## Driver portal (driver.html)
Open `https://YOUR-SITE/driver.html`.
1. Publish the new `firestore.rules`.
2. Staff sign in on `driver.html`. Open **Drivers** and add the driver's name, email and WhatsApp number.
3. In Firebase > Authentication > Users > Add user, create the same email with a password and give it to the driver.
4. Staff: **+ New delivery**, then **Send to drivers**. Drivers with the page open hear a beep. Staff can also tap the WhatsApp buttons.
5. The driver accepts and gets a 4-digit code. He goes to Maka Nana and says it. Staff types it under **In progress** and taps **Verify and hand over**.
6. The driver taps **Mark as delivered**. Staff see every step with times.

## How deliveries flow (linked)
1. A customer chooses **Deliver to me** and sends the order. It appears in the Maka Nana portal under **Waiting for payment** with the address.
2. Staff tap **Send to drivers** and enter the delivery fee. Drivers get a beep, and staff can WhatsApp them from driver.html.
3. A driver accepts and gets a 4-digit code. He tells it to Maka Nana.
4. Staff open the portal **Deliveries** tab, type the code and tap **Verify and hand over**.
5. The driver taps **Mark as delivered** on driver.html.
6. The customer's tracking screen updates at each step. For this, a staff member must have the portal open.

## Security notes
- Staff access is checked by the Firestore rules, not the page.
- Customer name, phone and address are in a separate collection that only staff and the accepting driver can read.
- Add authorized domains in Authentication > Settings after you connect your domain.
