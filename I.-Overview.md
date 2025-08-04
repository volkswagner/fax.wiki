## Introduction

Fax is a Frappe application integrated with Telnyx that enables users to send faxes digitally. It uses the Telnyx Programmable Fax API to facilitate fax communication directly within the Frappe Desk UI.

## Telnyx Programmable Fax API

[Telynx Programmable Fax API](https://developers.telnyx.com/docs/programmable-fax/get-started) is a powerful tool that allows sending and receiving faxes seamlessly through HTTP endpoints.

## Features

Fax takes advantage of Telnyx’s ease-of-use and Frappe’s flexibility to offer the following features:

1. Unique Senders  
   A sender profile can be configured for each User through the Fax Sender DocType.   
2. Send Re-attempts  
   If an Outgoing Fax has already been delivered or has failed to send, it can still be sent again.  
3. Real-time Feedback  
   The app communicates with the Telnyx webhook to receive updates about sent faxes with very little delay. 