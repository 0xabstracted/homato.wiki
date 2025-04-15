# Getting Started with Homato

## Prerequisites

Before you begin, ensure you have:

- Node.js v14+
- Arduino IDE
- ESP8266 board
- Relay module
- Basic electronics tools

## Quick Start

1. **Clone the Repository**
   ```bash
   git clone https://github.com/0xabstracted/homato.git
   cd homato
   ```

2. **Set Up the Backend**
   ```bash
   cd homato-control-system
   npm install
   ```

3. **Configure Environment**
   - Copy `.env.example` to `.env`
   - Update MQTT credentials

4. **Start the Server**
   ```bash
   npm start
   ```

5. **Access the Interface**
   - Open `http://localhost:3000`
   - Default login (if applicable)

## Next Steps

- [Detailed Installation Guide](Installation-Guide)
- [Hardware Setup Instructions](Hardware-Setup)
- [Configuration Options](Configuration)