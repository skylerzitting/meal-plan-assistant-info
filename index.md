---
title: Meal Plan Assistant
description: A personal AI-powered SMS assistant for meal planning, recipe ideas, and cooking tips.
---

# Meal Plan Assistant

A personal, AI-powered SMS assistant that helps with meal planning, recipe ideas, and cooking tips. The user sends a text message describing what they have on hand or what they're craving, and the assistant replies with a recipe suggestion or answer.

---

## What it does

The assistant uses a large language model (OpenAI) to answer meal-planning questions sent over SMS. It maintains short-term conversation context per sender so it can handle follow-up questions naturally.

### Sample exchange

> **You:** What can I make with chicken, rice, and broccoli?
>
> **Assistant:** Easy stir-fry: dice the chicken and sear it until golden, add the broccoli with a splash of soy sauce and garlic, then serve over the rice. About 20 minutes total.

> **You:** What if I add an egg?
>
> **Assistant:** Crack it in during the last minute of cooking and scramble it through — turns the dish into a quick chicken-and-broccoli fried rice.

---

## Who uses it

This is a **personal-use application** operated by a single individual (the developer / operator). It is not a commercial service. There are no public sign-ups, no marketing lists, and no third-party users. The only person who texts the assistant is the operator themselves, using a phone number they have configured in the application.

---

## Consent (opt-in)

The sole user is the operator of the application. They opt in by configuring their own phone number directly in the application's local configuration file. No third-party messaging is performed.

---

## Opt-out

The user can opt out at any time by:

1. **Replying STOP** to any message from the assistant. Twilio's automatic compliance handling will block further messages from the application's number to that recipient. (Reply `START` or `UNSTOP` to opt back in.)
2. **Removing their phone number** from the application's local configuration, which prevents the assistant from initiating any outbound messages.

---

## Message types and frequency

- **Type:** Conversational — replies to incoming user messages only. No automated marketing, no scheduled broadcasts.
- **Frequency:** Low. Roughly 5–30 messages per day during use, often zero.

---

## Privacy

- Inbound messages are sent to the OpenAI API to generate a reply, then the reply is sent back to the user's phone via Twilio.
- No data is shared with any other third parties.
- No data is sold or used for marketing.
- Conversation history is held in volatile memory and cleared when the server restarts.

---

## Contact

This is a personal project. For questions about how it works, see the source repository or contact the operator.

---

*This page exists primarily to satisfy SMS carrier verification requirements for the Twilio toll-free number used by this personal project.*
