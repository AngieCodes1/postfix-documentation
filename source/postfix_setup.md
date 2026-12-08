# Postfix Mail Server Configuration

## Introduction

Postfix is an open-source mail transfer agent (MTA) used to send and route email messages between mail servers.

This project documents the installation and configuration of Postfix on Ubuntu Linux using Gmail as an SMTP relay.

## Project Objectives

- Install and configure Postfix.
- Configure Gmail as the outgoing SMTP relay.
- Enable SMTP authentication.
- Configure TLS encryption.
- Test outgoing email delivery.
- Troubleshoot common configuration issues.

## Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Linux |
| Mail Transfer Agent | Postfix |
| SMTP Relay | smtp.gmail.com |
| SMTP Port | 587 |
| Security | TLS and SASL authentication |

## Postfix Configuration

Postfix uses its main configuration file:

`/etc/postfix/main.cf`

This file controls how Postfix handles outgoing email, relay connections, and authentication.

## Gmail SMTP Relay

The Gmail SMTP relay allows Postfix to send outgoing messages through Google's SMTP service.

The relay server is configured as:

`smtp.gmail.com:587`

TLS encryption and SASL authentication are used to secure the connection.

## Testing

After configuration, email delivery can be tested by sending a test message and checking the Postfix mail logs for successful delivery.

A successful delivery typically includes:

`status=sent`

## Troubleshooting

Common issues include:

- Incorrect SMTP credentials.
- Incorrect relay configuration.
- TLS connection errors.
- Incorrect file permissions.
- Duplicate settings in the Postfix configuration.

## Conclusion

This project demonstrates how Postfix can be configured on Ubuntu to send email through Gmail using SMTP authentication and TLS encryption.
