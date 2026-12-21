# `rattle-amqp`

Sans-I/O **AMQP 0-9-1** (RabbitMQ / LavinMQ) wire protocol codec, recursive `FieldTable` serializer, multi-frame message assembler, and topic routing-key matcher (`*` / `#`) written in 100% pure Rattle.

## Features

- **AMQP 0-9-1 Binary Frame Envelope**: `"AMQP\x00\x00\x09\x01"` handshake preamble, 7-byte `[type, channel_be, size_be]` header + `0xCE` frame-end marker for `METHOD` (`1`), `HEADER` (`2`), `BODY` (`3`), and `HEARTBEAT` (`8`) frames.
- **Recursive `FieldTable` & `BasicProperties`**: Full encoding and decoding of AMQP typed values (`Bool`, `I8`, `I16`, `I32`, `I64`, `F64`, `LongString`, `ByteArray`, `Timestamp`, `Table`, `Array`, `Void`) and Class `60` `BasicProperties` 16-bit presence flags.
- **Core Broker Classes & Topic Routing**: `Connection` (`Start`/`StartOk`/`Tune`/`TuneOk`/`Open`/`OpenOk`/`Close`), `Channel` (`Open`/`OpenOk`/`Close`), `Exchange` (`Declare`/`DeclareOk`), `Queue` (`Declare`/`DeclareOk`/`Bind`/`BindOk`), `Basic` (`Qos`/`Consume`/`Publish`/`Deliver`/`Ack`/`Nack`), multi-chunk body framing, and AMQP topic binding wildcard matching (`*` and `#`).

## License

Apache-2.0
