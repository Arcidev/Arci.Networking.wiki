## License
* Changed license from Apache 2.0 to MIT.

## PacketBuilder class
* Newly added class.
* Represents builder for packet. Class allows to write with builder everything that is possible to write to Packet.

## AesEncryptor class
* Removed methpd "byte[] Encrypt(string)".
* Added method "byte[] Encrypt(string, Encoding)" with default encoding value "null" (ASCII will be used in case of null).
* Added method "string Decrypt(byte[], Encoding)" with default encoding value "null" (ASCII will be used in case of null).
* Method "byte[] Decrypt(string)" marked as obsolete.
