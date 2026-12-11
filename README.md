# PR Marketing Add-ons for Google Tag Manager

Custom tag template that loads PR Marketing Add-ons on a website: a cookie banner with Google Consent Mode v2, pop-ups and other modules, configured in the PR Marketing builder.

## How to use

1. Add the template **PR Marketing Add-ons** from the Community Template Gallery.
2. Create a tag of this type and enter your **Site ID** (as shown in the builder).
3. Use the trigger **Consent Initialization - All Pages**.
4. Publish the container.

What the tag does:

- Sets the Consent Mode v2 defaults. Without a stored choice everything except `security_storage` is denied (with `wait_for_update`). With a stored choice (cookie `pb_consent`) the defaults follow that choice right away.
- Optional: `url_passthrough` and `ads_data_redaction`.
- Loads the Add-ons runtime and the site configuration from `prmarketing.nl/pb/`.

## Nederlands

Tagtemplate voor de Add-ons van PR Marketing (cookiebanner met Consent Mode v2, pop-ups en meer). Vul de site-ID in en gebruik de trigger Consent Initialization - All Pages.

## License

Apache 2.0
