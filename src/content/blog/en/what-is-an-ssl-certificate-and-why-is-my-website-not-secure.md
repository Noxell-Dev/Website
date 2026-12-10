---
title: "What Is an SSL Certificate and Why Does My Browser Say My Website Is Not Secure?"
description: "Does your browser say your website is not secure? Learn what an SSL certificate is, why the warning appears, which types exist, and how to fix it step by step."
date: 2026-12-10
locale: en
tags: ["SSL certificate", "website security", "HTTPS", "cybersecurity"]
draft: false
---

You open your own website and, next to the address, the browser shows a warning: "Not secure". Or worse: a full-page warning saying the connection is not private. You haven't changed anything, the site loads just like always, and yet your visitors see that message before they see your content.

The cause is almost always the same: there is no SSL certificate, or the one you have has a problem. The good news is that it can be fixed, in most cases, in a few minutes and without paying anything. This guide explains what an SSL certificate is, why that warning appears, and how to fix it step by step.

## What Is an SSL Certificate?

An SSL certificate is a small digital file installed on your website's server that does two things:

1. **It encrypts the connection** between your visitor's browser and your server, so nobody in between can read what is sent.
2. **It proves that your domain is who it claims to be**, because it was signed by a certificate authority that browsers trust.

It is what turns `http://` into `https://` and makes the padlock appear next to the address. Without it, everything travelling between the visitor and your site — passwords, forms, payment details — goes in plain text, and anyone on the same network could read it.

The name is a little misleading: SSL (Secure Sockets Layer) is the original protocol, retired long ago because it was no longer secure. What is actually used today is its successor, TLS (Transport Layer Security), but everyone still says "SSL certificate".

## SSL, TLS and HTTPS: How They Differ

They are used as if they were the same thing, but they are three different pieces:

- **The SSL certificate** is the file: it contains your public key, your domain name, who issued it, and how long it is valid for.
- **TLS** is the protocol: the rules the browser and the server use to encrypt the connection.
- **HTTPS** is the result: the secure version of HTTP that you see in the address bar when everything above is working.

In short: the certificate is the file, TLS is the protocol, and HTTPS is what appears in the address bar.

## How Does an SSL Certificate Work?

Every time someone opens your site, the browser and the server negotiate a secure connection in a process called the *handshake*. It happens in milliseconds, and the visitor never notices:

1. **The browser connects** and asks the server to identify itself.
2. **The server replies** by sending a copy of its certificate, with the public key inside.
3. **The browser verifies** that the certificate was signed by a trusted authority, that it has not expired, and that the name matches the domain being visited.
4. **A session key is agreed** and from then on everything travelling between the two is encrypted.

If any of those checks fails, the visitor sees a warning instead of your content. That is why a certificate problem can cost you a visitor before they read a single line.

## Why the "Not Secure" Warning Appears

The warning does not always mean the same thing. These are the most common causes, from the most frequent to the rarest:

### 1. Your website has no certificate

This is the number one cause. If your site loads over `http://` and a certificate was never installed, Chrome, Firefox, Safari and Edge show "Not secure" next to the address. It is not a bug: the browser is warning you that the connection is not encrypted.

### 2. The certificate has expired

Every certificate has an expiry date. Free ones last 90 days and renew themselves if automatic renewal is set up correctly; if it fails, the certificate expires and the browser blocks the site with a warning page. It is one of the most common failures on sites that "suddenly" stop working.

### 3. The domain name does not match

A certificate is issued for a specific address. If it covers `yourdomain.com` but not `www.yourdomain.com` (or the other way round), or if a certificate from another domain was installed, the browser rejects it. It is the classic error after changing domains or adding a new subdomain.

### 4. It is a self-signed certificate

If the certificate was signed by the server itself instead of a recognised authority, the browser has no way to verify it and shows the warning. Self-signed certificates are fine for internal testing, never for a public website.

### 5. Mixed content

The page loads over HTTPS, but some images, videos or scripts load over `http://`. The browser then removes the padlock or marks part of the page as not secure. This usually happens when migrating an old site to HTTPS without updating its internal links.

### 6. There is no redirect from HTTP to HTTPS

The certificate is correctly installed, but the `http://` version is still open and it is the one that gets indexed or shared by your customers. Without a redirect that forces HTTPS, some of your visitors will keep arriving through the insecure version.

## What Does a Website Without HTTPS Cost Your Business?

It is not just a technical detail. A website flagged as not secure:

- **Loses trust instantly.** Many visitors close the page when they see the warning, especially if they were about to fill in a form or buy something.
- **Loses sales.** Nobody wants to enter payment details on a website their own browser flags as insecure.
- **Loses positions on Google.** Google has used HTTPS as a ranking signal for years, and Chrome explicitly marks every HTTP page as "Not secure".

In practice, a website without HTTPS looks abandoned or unprofessional today, even if the content is good.

## Types of SSL Certificates: DV, OV and EV

Certificates are classified by what the authority checks before issuing them. The encryption is the same in all three; only the level of verification changes:

### DV (domain validation)

Only domain control is checked, with a file on the website or a DNS record. It is issued in minutes and automatically. It is the type used by all free certificates, and it is enough for the vast majority of websites, blogs and shops.

### OV (organization validation)

As well as the domain, the company is verified to really exist: registration documents, address and phone number. The organization's name is written inside the certificate. Issuing takes from one to several days.

### EV (extended validation)

The strictest verification of the company. Browsers used to show it with a green bar carrying the company name, but Chrome and Safari stopped highlighting it years ago because users did not pay attention to that signal. Today it only makes sense when a bank, a contract or a tender requires it.

There are also variants depending on the domains they cover: **wildcard**, which protects a domain and all its subdomains (`*.yourdomain.com`), and **multi-domain**, which covers several different domains with a single certificate.

## Free or Paid Certificate?

A free certificate encrypts the connection exactly the same as a paid one: the browser does not tell them apart by level of protection. The difference is in what gets checked, how long it lasts, and who handles the renewal.

The best-known free option is **Let's Encrypt**, a non-profit authority that issues DV certificates through the ACME protocol: a program on the server validates the domain, gets the certificate and renews it on its own. Most hosting providers include it for free in their panels and activate it with one click. ZeroSSL is another similar free alternative.

Paying makes sense in these cases:

- **You need an OV or an EV certificate**, because a client, a bank or a contract requires it. Let's Encrypt only issues DV.
- **You want support and a warranty.** Paid authorities offer direct help and insurance that covers certain damages if the certificate fails.
- **Your server does not renew on its own.** A paid certificate lasts longer (up to 200 days), so you will change it fewer times a year.

For a normal website, a blog or a small shop, the free one is the usual choice. What matters is not paying, it is that it renews itself and does not expire.

## How to Get an SSL Certificate, Step by Step

### If your website is on shared hosting

1. Log in to your hosting panel (cPanel, Plesk, or your provider's own panel).
2. Look for the "SSL", "Security" or "Let's Encrypt" section.
3. Activate the free certificate for your domain, and include the `www` version too.
4. Turn on the "Force HTTPS redirect" option so all traffic uses the secure version.
5. Check that the site loads with the padlock.

### If your website is on a VPS or your own server

1. Install Certbot, Let's Encrypt's official tool.
2. Run the command for your web server (for example, `sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com`).
3. Certbot verifies the domain, installs the certificate and sets up the redirect to HTTPS.
4. Test automatic renewal with `sudo certbot renew --dry-run`.

### If you use Cloudflare or another CDN

Many services such as Cloudflare offer a free certificate on their layer: turn on "Full" or "Full (strict)" mode and the traffic between the visitor and Cloudflare is encrypted. Make sure there is also a valid certificate between Cloudflare and your server, or the chain will not be complete.

## How to Check That Everything Works

After installing it, run these three checks:

1. **Open your site in the browser** and confirm the padlock appears and the address starts with `https://`. Click the padlock to see who the certificate was issued to and how long it is valid for.
2. **Try the version without the "s"**: type `http://yourdomain.com` and confirm it redirects you automatically to the secure version.
3. **Scan the site with SSL Labs** (ssllabs.com/ssltest): it gives you a grade from A to F and flags configuration problems, such as old protocols or mixed content.

If something fails, the SSL Labs report itself and the browser message will tell you which of the six causes above is the culprit.

## Frequently Asked Questions

### Is a free SSL certificate safe?

Yes. It encrypts the connection just as strongly as a paid one. What changes is the level of company verification and the duration, not the protection.

### How long does an SSL certificate last?

Free ones from Let's Encrypt last 90 days and renew automatically. Paid ones last longer, but the rules are getting stricter: since March 2026 no public certificate can last more than 200 days, and that limit will keep dropping in the coming years. That is why automatic renewal matters more and more.

### Does HTTPS improve SEO?

Yes, it is a ranking signal Google takes into account, although a small one compared to other factors. Its real effect is bigger on trust and conversions: a site with the padlock keeps more visitors than one flagged as not secure.

### Do I need a certificate if my website does not sell anything?

Yes. Even with no payments or forms, browsers flag every site without HTTPS as not secure, and your visitors see the warning anyway. And without encryption, anyone on the same network can see which pages they visit.

### Does an SSL certificate protect my website from hackers?

Not entirely. The certificate encrypts the connection and proves your domain, but it does not protect the server, the website's code, or weak passwords. It is a necessary layer of security, but not the only one.

## Conclusion

The SSL certificate is what sits behind the browser padlock: it encrypts the connection between your visitors and your website and proves that your domain is who it claims to be. When the browser says your website is not secure, it is almost always for one of six reasons: there is no certificate, it has expired, it does not match the domain, it is self-signed, there is mixed content, or the redirect to HTTPS is missing.

For most websites, the fix is a free Let's Encrypt certificate with automatic renewal, which takes a few minutes to activate from the hosting panel. Check the padlock, the redirect and the expiry date, and the warning will disappear. And if someone else manages your website, you now know exactly what to ask them for: HTTPS enabled, forced redirect, and automatic renewal.
