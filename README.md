# WhatsApp Message Sender

A small Java Swing application that sends the text you type as a WhatsApp message through the [UltraMsg](https://ultramsg.com/) API.

## Tech stack

Java, Swing, [OkHttp](https://square.github.io/okhttp/)

## Getting started

You need a JDK, the OkHttp library with its dependencies on the class path, and an UltraMsg account with an instance.

1. In `src/com/aspose/whatsapp/Whatsapp.java`, replace these placeholders:
   - `your token` with your UltraMsg token
   - `yourInstanceID` with your instance ID
   - `+phoneNumber` with the recipient's number, including the country code
2. Compile and run the `com.aspose.whatsapp.Whatsapp` class.
3. Type a message and press **Send**.

Do not commit your real token. Anyone who has it can send messages from your account.

## License

Released under the [MIT License](LICENSE).
