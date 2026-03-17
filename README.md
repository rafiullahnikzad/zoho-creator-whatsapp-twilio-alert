# zoho-creator-whatsapp-twilio-alert

![Zoho Creator](https://img.shields.io/badge/Zoho-Creator-blue) ![Deluge](https://img.shields.io/badge/Language-Deluge-orange) ![Topic](https://img.shields.io/badge/Topic-Communication-green)

## Business Problem

Customers call support repeatedly for order updates. Email notifications are missed. Businesses need WhatsApp-native notifications without third-party platforms.

## Solution

On order status change, call Twilio WhatsApp API with a status-specific message directly from Deluge. Update Creator record with send confirmation.

## Use Case

E-commerce, delivery, and logistics businesses wanting real-time WhatsApp order notifications — zero third-party automation tools needed.

## Trigger

**On Edit — Order_Status Form**

## Fields Required

| Field Link Name | Type | Notes |
|---|---|---|
| order_status | Dropdown | Shipped/Out for Delivery/Delivered |
| customer_phone | Single Line | Format: +923001234567 |
| customer_name | Single Line | |
| order_id | Single Line | |
| last_whatsapp_sent | Date | Auto-updated |
| whatsapp_status | Single Line | Sent/Failed |

## Setup

1. Create Twilio account and enable WhatsApp sandbox.
2. Replace YOUR_TWILIO_ACCOUNT_SID and YOUR_TWILIO_AUTH_TOKEN.
3. For production, register an approved WhatsApp Business Number.
4. Add script to Order_Status form On Edit workflow.

## Deluge Script

```javascript
// ============================================================
// SCRIPT: WhatsApp Notification via Twilio
// TRIGGER: On Edit - Order_Status Form
// AUTHOR: Rafiullah Nikzad | rafiullahnikzad.netlify.app
// ============================================================

newStatus = input.order_status;
customerPhone = input.customer_phone;
customerName = input.customer_name;
orderID = input.order_id;
twilioSID = "YOUR_TWILIO_ACCOUNT_SID";
twilioToken = "YOUR_TWILIO_AUTH_TOKEN";
twilioFrom = "whatsapp:+14155238886";

if(newStatus == "Shipped")
{
    msgBody = "Hi " + customerName + "! Order #" + orderID + " has been shipped.";
}
else if(newStatus == "Out for Delivery")
{
    msgBody = "Hi " + customerName + "! Order #" + orderID + " is out for delivery today!";
}
else if(newStatus == "Delivered")
{
    msgBody = "Order #" + orderID + " delivered! Thank you, " + customerName + "!";
}
else
{
    msgBody = null;
}

if(msgBody != null)
{
    twilioUrl = "https://api.twilio.com/2010-04-01/Accounts/" + twilioSID + "/Messages.json";
    msgParams = map();
    msgParams.put("From", twilioFrom);
    msgParams.put("To", "whatsapp:" + customerPhone);
    msgParams.put("Body", msgBody);
    authHeader = zoho.encryption.base64Encode(twilioSID + ":" + twilioToken);
    headers = map();
    headers.put("Authorization", "Basic " + authHeader);
    response = invokeurl
    [
        url: twilioUrl
        type: POST
        parameters: msgParams
        headers: headers
    ];
    input.last_whatsapp_sent = today();
    input.whatsapp_status = "Sent";
}
```

## Notes

- Twilio sandbox requires recipients to opt-in by sending a join code.
- Store twilioSID and twilioToken in a Settings form for easy management.
- For production use an approved WhatsApp Business Profile on Twilio.

---
**Author:** Rafiullah Nikzad — Senior Zoho Developer
**Portfolio:** rafiullahnikzad.netlify.app | **Community:** Zoho Afghanistan on LinkedIn
