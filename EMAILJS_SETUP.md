``# EmailJS Setup Guide for Portfolio Contact Form

This guide will help you set up EmailJS to receive emails from your portfolio's contact form.

## Step 1: Create an EmailJS Account

1. Go to [EmailJS](https://www.emailjs.com/)
2. Click **Sign Up** and create a free account
3. Verify your email address

## Step 2: Add an Email Service

1. Once logged in, go to **Email Services** from the dashboard
2. Click **Add New Service**
3. Choose your email provider (Gmail is recommended):
   - **Gmail**: Select Gmail and connect your Google account
   - **Outlook**: Select Outlook and connect your Microsoft account
   - **Other**: You can use any SMTP email service
4. After connecting, note down your **Service ID** (e.g., `service_xxxxxxx`)

## Step 3: Create an Email Template

1. Go to **Email Templates** from the dashboard
2. Click **Create New Template**
3. Set up your template with the following configuration:

### Template Settings:

- **Template Name**: Portfolio Contact Form
- **Template ID**: Note this down (e.g., `template_xxxxxxx`)

### Template Content:

```
Subject: New Message from {{from_name}} - {{subject}}

From: {{from_name}}
Email: {{from_email}}
Subject: {{subject}}

Message:
{{message}}

---
This message was sent from your portfolio contact form.
Reply-to: {{reply_to}}
```

### Template Variables (these are already in your code):

- `{{from_name}}` - Sender's name
- `{{from_email}}` - Sender's email
- `{{subject}}` - Email subject
- `{{message}}` - Email message
- `{{to_email}}` - Your email (avinashk17avi@gmail.com)
- `{{reply_to}}` - Reply-to email address

4. Set the **To Email** field to: `{{to_email}}` or directly to `avinashk17avi@gmail.com`
5. Set the **Reply To** field to: `{{reply_to}}`
6. Click **Save**

## Step 4: Get Your Public Key

1. Go to **Account** → **General**
2. Find your **Public Key** (it looks like: `abcD1efGH2ijK3lmN`)
3. Copy this key

## Step 5: Update Your Portfolio Code

Open your `index.html` file and replace the following placeholders:

### 1. Replace the Public Key (around line 1929):

```javascript
// Find this line:
emailjs.init("YOUR_PUBLIC_KEY");

// Replace with:
emailjs.init("your_actual_public_key_here");
```

### 2. Replace Service ID and Template ID (around line 1965):

```javascript
// Find this line:
emailjs.send("YOUR_SERVICE_ID", "YOUR_TEMPLATE_ID", templateParams);

// Replace with:
emailjs.send("service_xxxxxxx", "template_xxxxxxx", templateParams);
```

### Example of complete configuration:

```javascript
// Initialize EmailJS
function initEmailJS() {
  emailjs.init("abcD1efGH2ijK3lmN"); // Your actual public key
}

// In the contact form handler:
emailjs.send("service_abc1234", "template_xyz5678", templateParams);
```

## Step 6: Test Your Contact Form

1. Open your portfolio in a web browser
2. Navigate to the Contact section
3. Fill out the form with test data
4. Click "Send Message"
5. Check your email (avinashk17avi@gmail.com) for the test message

## Troubleshooting

### Issue: No emails received

- Check your spam/junk folder
- Verify all IDs are correct in the code
- Check the browser console for error messages
- Make sure you're connected to the internet

### Issue: "Invalid public key" error

- Double-check your public key is correct
- Make sure there are no extra spaces or quotes

### Issue: "Service not found" error

- Verify your Service ID is correct
- Make sure the email service is active in EmailJS dashboard

### Issue: "Template not found" error

- Verify your Template ID is correct
- Make sure the template is saved and active

## EmailJS Free Plan Limits

The free plan includes:

- **200 emails/month**
- **2 email templates**
- **1 email service**

This should be sufficient for a portfolio website. If you need more, consider upgrading to a paid plan.

## Security Notes

1. **Never commit sensitive data**: The public key is safe to include in your code, but never include private keys or API secrets
2. **Rate limiting**: EmailJS has built-in rate limiting to prevent spam
3. **CAPTCHA**: Consider adding reCAPTCHA for additional spam protection (optional)

## Additional Resources

- [EmailJS Documentation](https://www.emailjs.com/docs/)
- [EmailJS Dashboard](https://dashboard.emailjs.com/)
- [Contact Form Examples](https://www.emailjs.com/docs/examples/)

## Support

If you encounter any issues:

1. Check the [EmailJS FAQ](https://www.emailjs.com/docs/faq/)
2. Visit [EmailJS Community Forum](https://www.emailjs.com/forum/)
3. Contact EmailJS support through their dashboard

---

**Important**: After setting up, test your form immediately to ensure everything works correctly before making your portfolio live!
