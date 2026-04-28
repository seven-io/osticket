<p align="center">
  <img src="https://www.seven.io/wp-content/uploads/Logo.svg" width="250" alt="seven logo" />
</p>

<h1 align="center">seven SMS for osTicket</h1>

<p align="center">
  Send SMS from within tickets in <a href="https://osticket.com/">osTicket</a> via the seven gateway, plus event-based dispatch on ticket creation.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-teal.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/osTicket-1.17%2B-blue" alt="osTicket 1.17+" />
  <img src="https://img.shields.io/badge/PHP-7.4%2B-purple" alt="PHP 7.4+" />
</p>

---

## Features

- **Send SMS from a Ticket** - Click *More > Send SMS* on any open ticket
- **Auto-Resolve Recipient** - When the assignee has a mobile-phone number, it's pre-filled
- **Event-Based Dispatch** - Auto-fire SMS to the assigned staff or team lead on ticket creation
- **Mail-Template Driven** - Reuse osTicket's mail templates as SMS bodies

## Prerequisites

- [osTicket](https://osticket.com/) 1.17+ (tested with 1.17.2)
- A [seven account](https://www.seven.io/) with API key ([How to get your API key](https://help.seven.io/en/developer/where-do-i-find-my-api-key))

## Installation

1. Download the [latest release](https://github.com/seven-io/osticket/releases/latest/download/seven-osticket-latest.zip).
2. Extract it into `/path/to/osticket/include/plugins/`.
3. In the admin go to **Manage > Plugins**, click **Add New Plugin** and install **seven**.
4. Create a new plugin instance and paste your API key.
5. Set **Status** to *Active*.

## Usage

### Send an SMS from a ticket

Open a ticket, click the **More** (cog icon) menu and pick **Send SMS**. If the assignee has a mobile-phone number set, the recipient field is pre-filled.

### Event-based dispatch on ticket creation

In the plugin instance settings:

1. Pick a mail template - its body becomes the SMS body.
2. Toggle *Send SMS after ticket creation*.

The plugin then SMSes the assigned staff member or team lead on every new ticket.

## Support

Need help? Feel free to [contact us](https://www.seven.io/en/company/contact/) or [open an issue](https://github.com/seven-io/osticket/issues).

## License

[MIT](LICENSE)
