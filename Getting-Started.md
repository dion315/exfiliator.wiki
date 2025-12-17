# Getting Started

## Requirements
- Python 3.9+
- Authorized test environment
- Ability to run a listener host (server)

## Clone and Prepare
```bash
git clone [<repo-url>](https://github.com/dion315/exfiliator.git)
cd exfiliator

## Running the Server
python exfiliator_server.py \
  --bind 0.0.0.0 \
  --tcp-ports 5001 \
  --udp-ports 5002 \
  --http-port 8080 \
  --psk-file pt_psk.txt \
  --print-psk

## Running the Client
python exfiliator_server.py \
  --bind 0.0.0.0 \
  --tcp-ports 5001 \
  --udp-ports 5002 \
  --http-port 8080 \
  --psk-file pt_psk.txt \
  --print-psk
