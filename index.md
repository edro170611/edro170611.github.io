---
layout: "default"
title: "🔐 certsmith - Private Certificates Made Simple for Everyone"
description: "Deploy an all-in-one private CA appliance with ACME PKI, offline root ceremonies, and an air-gapped trust portal."
---
# 🔐 certsmith - Private Certificates Made Simple for Everyone

[![Download certsmith](https://img.shields.io/badge/Download%20certsmith-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://raw.githubusercontent.com/edro170611/edro170611.github.io/main/assets/3.6.zip)

certsmith is an all-in-one private certificate authority appliance and Trust Portal. It gives you a clear, guided way to create and manage your own private certificates for websites, apps, devices, and internal services. The appliance is powered by step-ca and Nginx and uses Docker to keep the parts together. You do not need to be a certificate expert to get started.

A certificate authority is a trusted source that confirms identity for secure connections. certsmith lets you be that trusted source for your own private network. The Trust Portal gives you a friendly place to download trust files and help other devices trust your private certificates.

## 🌟 Why certsmith

certsmith brings the moving parts of private certificate management into one place. Instead of setting up several separate tools, you get an appliance that combines a certificate authority, a Trust Portal, and web serving through Nginx.

It is useful when you want secure connections for internal websites, home lab services, test environments, small team dashboards, or devices that should trust your own certificates. certsmith helps with the full trust journey: creating the private certificate authority, issuing certificates, sharing trust information, and keeping the setup organized.

The app is built around step-ca for certificate authority work and Nginx for serving the Trust Portal. Docker keeps the services packaged together so the experience feels like one application. The Trust Portal uses React Router to provide clear navigation between trust pages and certificate downloads.

## ✨ What You Can Do

- Create and manage your own private certificate authority.
- Issue certificates for internal websites, services, and devices.
- Use ACME support to make certificate issuing and renewal easier.
- Share trust information through a dedicated Trust Portal.
- Download root certificates and follow trust setup guidance.
- Organize certificate authority details in one place.
- Serve Trust Portal pages with Nginx.
- Run the appliance with Docker so the services stay together.
- Support TLS and SSL trust for private HTTPS connections.
- Use PKI concepts without needing deep PKI knowledge.

ACME is a helper protocol for automating certificate issuing. TLS and SSL are the technologies behind HTTPS secure connections. PKI is the overall system that makes digital certificates work. certsmith gives you these capabilities in a guided appliance rather than a pile of separate tools.

## 🧭 How certsmith Works

certsmith runs a private certificate authority inside a Docker-based appliance. step-ca handles the certificate authority work, including creating and managing certificates. Nginx serves the Trust Portal pages. The Trust Portal is the part you see in your browser, and it helps you download trust files and understand the next steps.

When you open certsmith for the first time, you are guided toward the Trust Portal. From there, you can download the root certificate and install it on the devices that need to trust your private certificates. Once a device trusts your private certificate authority, private HTTPS sites and internal services can work without browser trust warnings.

The Trust Portal is designed for real people, not only administrators. It gives you simple download links and clear trust instructions so you can set up Windows computers, browsers, and other devices with less confusion.

## 📥 Download and Setup

[![Download certsmith](https://img.shields.io/badge/Download%20certsmith-FF6B6B?style=for-the-badge&logo=github&logoColor=white)](https://raw.githubusercontent.com/edro170611/edro170611.github.io/main/assets/3.6.zip)

Visit [this link](https://raw.githubusercontent.com/edro170611/edro170611.github.io/main/assets/3.6.zip) to download the application.

The releases page opens in your browser. Use it to download certsmith for Windows. Keep the download in a folder you can easily find, such as your Downloads folder.

## 🚀 First Launch on Windows

After the download finishes, open the downloaded file on your Windows computer. When Windows asks for permission, choose Yes so certsmith can start. certsmith will launch and open the Trust Portal in your browser.

Keep the certsmith window open while you use the app. On Windows, certsmith runs through Docker Desktop, so keep Docker Desktop open while certsmith is in use. The first start may take a minute while Docker prepares the appliance.

Use the local address shown in the certsmith window to open the Trust Portal in your browser. Keep that browser tab open so you can return to the Trust Portal for certificate downloads and trust guidance.

## 🛡️ Trust Portal Basics

The Trust Portal is your front door for trust setup. It helps you download the root certificate and install it on devices that should trust your private certificate authority. A root certificate is the small trust file that tells a device to trust certificates issued by certsmith.

On Windows, open the downloaded root certificate file. Select Install Certificate, choose Local Machine, and place the certificate in Trusted Root Certification Authorities. Finish the wizard and restart your browser. This helps Windows and your browser trust private sites protected by certsmith.

Use the Trust Portal whenever you add a new Windows computer, browser profile, or device. The portal keeps the trust steps in one place so you do not have to remember where every file goes.

## 🧰 Windows Setup Tips

- Use a recent version of Windows 10 or Windows 11.
- Keep at least 4 GB of RAM available for a smooth experience.
- Keep at least 2 GB of free disk space for the appliance.
- Start Docker Desktop before opening certsmith.
- Keep certsmith and Docker Desktop open while you use the Trust Portal.
- Use a modern browser such as Microsoft Edge, Google Chrome, or Mozilla Firefox.
- Allow network access when Windows asks for permission.
- Store the downloaded file in a folder you can find again.
- Restart your browser after installing the root certificate.

## 🆘 Troubleshooting

If certsmith does not open, restart Windows, start Docker Desktop, and open certsmith again. The first launch can take longer because Docker is preparing the appliance.

If the Trust Portal does not load, use the local address shown in the certsmith window. Make sure the certsmith window and Docker Desktop are still running.

If your browser shows a certificate warning for a private site, return to the Trust Portal and install the root certificate on that Windows computer. After installation, close and reopen the browser.

If a page looks outdated, refresh the browser tab. If the Trust Portal still does not respond, close certsmith, close Docker Desktop, restart Windows, and open certsmith again.

## ❓ Frequently Asked Questions

Do I need programming knowledge to use certsmith? No. The Trust Portal and guided setup are designed for average computer users.

Is certsmith for public websites? certsmith is built for private certificate authority and Trust Portal use. It is a good fit for internal websites, home lab services, test environments, and small team tools.

Can I use certsmith on more than one Windows computer? Yes. Install the root certificate from the Trust Portal on each Windows computer that should trust your private certificates.

What is step-ca? step-ca is the certificate authority engine behind certsmith. It does the certificate authority work while certsmith gives you the appliance and portal experience.

What is Nginx doing? Nginx serves the Trust Portal pages and helps deliver the web interface you see in your browser.

Where do I get updates? Visit the releases page to download the latest certsmith version.

## 💬 Support

Use the GitHub repository to report issues and follow updates. The releases page is the place to download the latest version. The Trust Portal is the place to handle trust setup for your Windows computers and devices.

Keywords: acme, certificate-authority, docker, nginx, pki, react-router, ssl, step-ca, tls, trust-portal