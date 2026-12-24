# Qbnox SMTP Plugin v4.5.3 - Security Release

**Update now if you have ever saved a Brevo API key with v4.5.2.**

## What was wrong

v4.5.2 wrote the Brevo API key to a file named `api.txt` two folders above the plugin (usually `wp-content/api.txt`, or `web/app/api.txt` on Bedrock). On most sites anyone could download that file.

## What changed

- The plugin no longer writes the API key to any file. It is stored in the database only.
- Composer can now install tagged releases (removed an outdated version number from `composer.json`).

## What you need to do

Updating does not remove an existing file or make an exposed key safe.

1. Update to v4.5.3.
2. Delete `api.txt` from the folder above.
3. Create a new API key in Brevo and save it in the plugin settings.
4. Send a test email, then revoke the old key in Brevo.
5. Check Brevo's sending logs for activity you do not recognise.

---

# Qbnox SMTP Plugin v2.1.0 - Release Note

We're excited to announce the latest update to **Qbnox Systems SMTP Plugin** - an enterprise-grade email solution for WordPress!

## 🎯 What's New

### Improved Documentation & Installation
- **New Bedrock Support**: Added Composer-based installation for modern WordPress workflows using Bedrock by Roots
- **Streamlined Installation Guide**: Reorganized documentation with four clear installation options to suit different workflows
- **Developer Resources**: Separated developer setup instructions into DEVELOPERS.md for cleaner documentation

### Installation Options
1. **Bedrock (Recommended)** - Composer-based: `composer require ugenkudupudiqbnox/qbnox-smtp`
2. **WordPress Admin Upload** - Download and upload via admin panel
3. **Manual Installation** - FTP/file manager upload
4. **Source Installation** - Direct GitHub clone for advanced users

## ✨ Key Features

- 🚀 **Enterprise SMTP** - Reliable email delivery
- 🌐 **Multisite Support** - Network-wide configuration
- 🔐 **OAuth Authentication** - Secure modern email providers
- 📊 **Email Analytics** - Track delivery, opens, and engagement
- 🔔 **Webhook Integration** - Real-time support for Amazon SES and Brevo
- 🧪 **Test Email Diagnostics** - Built-in troubleshooting tools
- 📝 **Email Logging** - Comprehensive debugging logs

## 📋 Requirements

- WordPress 6.0+
- PHP 8.0+

## 📥 Download

Get the latest release from our [GitHub repository](https://github.com/ugenkudupudiqbnox/qbnox-smtp/releases)

---

*For questions or support, please open an issue on our [GitHub repository](https://github.com/ugenkudupudiqbnox/qbnox-smtp/issues).*
