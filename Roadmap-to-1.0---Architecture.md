![architecture](http://www.plantuml.com/plantuml/png/dLHDYzim4BthLmoxXxO4cxQNt9PDqnOAPHlgz5o4DNP49OqPJKW_sFzU6OVD4AU5pHmcwBrvy-6CT9_5iknZ0CljpWksicSq-OTFWsKReQKuKC8aZVmA22NohMBppZew-DH3PqFMEeUTtGVPuazP1T-dY4cWBGxPgB18YTeTKqGGtgCnuYKWFE01LheXyo9W9o04xFkTWFDS64_9c8vjKTyyaCDcUGD_Z85YHxHPRfY4MWeZ0qThWyqP2cSv8u-4ijllmZRbZZY-VFN4FCx43RAtmVz-JeBYTNShvnXptexXmGhnXIO5X-N7aihAMPd5C7R_dnO_Kq_FKKxUw1dNbDBqdLMAnMqxmUWKvdo-25knf-E1lKo5BvRxaDn0FicLnOwG6cnn2jGeetMhuYPCjNOE1f_b_RkieOoozH4rrC-XB3IiDzyqLDTrESwNu5FpfQ9KRTUR-RzVE4g5kN9HTOehr_NH5DEB05LrztHrBZ6dGdFXsK3_vdKIjHSbGaiqLT_fktB6dAw2CTCZ11tH-3Cz6r31Lx8ksW64u4tzsjnZSliOp5y0)

<!---
'UML source
@startuml architecture
skinparam componentStyle uml2
skinparam shadowing false
skinparam defaultTextAlignment center

skinparam monochrome true

title New Architecture

'left to right direction

frame "NodeS7" {

    frame "S7Protocol" {
        class S7Parser {
            #_transform()
        }
        class S7Serializer {
            #_transform()
        }
    }

    frame "AddressTranslator" {
        class Step7Format {
            +parse()
        }
        class LogoFormat {
            +parse()
        }
    }
    
    class S7Connection {
        +#connected
        +#disconnected
        +#data
        +write()
    }
    
    class S7Endpoint {
        +#connected
        +#disconnected
        +connect()
        +disconnect()
        +readArea()
        +writeArea()
        +listDBs()
        +setTime()
        +getTime()
        +stopCPU()
        +...()
    }

    frame "ISO-on-TCP" {
        class ISOonTCPParser {
            #_transform()
        }
        class ISOonTCPSerializer {
            #_transform()
        }
    }
}

S7Connection -> S7Parser
S7Connection -> S7Serializer

S7Connection -> ISOonTCPParser
S7Connection -> ISOonTCPSerializer

S7Endpoint -> S7Connection
S7Endpoint .> Step7Format
S7Endpoint .> LogoFormat

center footer NodeS7 - Roadmap to 1.0
@enduml
-->

### ISO-on-TCP
These classes implement the underlining ISO-on-TCP protocol, providing two transform streams implementations that would parse and serialize from/to raw Buffers, interacting directly with the network.

### S7Protocol
These classes implement the S7 protocol itself that runs on top of ISO-on-TCP, with all its verbs and data structures. They also provide two transform streams implementations, much alike the ISO-on-TCP layer

### S7Connection
This class is a duplex stream, and represents a connection to a PLC. It speaks the same objects of the S7Protocol, and handles connection state, possibly controlling other state like max. number of packets in transit.

### S7Endpoint
This represents a device, and is the main interface for user interaction. This can handle auto reconnection (if configured) and offers high-level APIs for the user to interact with the device.

### AddressTranslator
These are helper classes that offer a translation service, capable of understanding addressing schemes commonly used (like `DB1.DBX0.0`) and outputting a JSON that NodeS7 can undestand