# Packets & Peers.

> A field guide to the JavaScript networking layer — from raw packets to peer-to-peer apps.

[[https://img.shields.io/badge/license-MIT-blue.svg]](./LICENSE)
[[https://img.shields.io/badge/PRs-welcome-brightgreen.svg]](CONTRIBUTING.md)
[[https://github.com/drylikov/packets-and-peers/actions/workflows/links.yml/badge.svg]](https://github.com/drylikov/packets-and-peers/actions/workflows/links.yml)
[[https://img.shields.io/github/last-commit/drylikov/packets-and-peers]](https://github.com/drylikov/packets-and-peers/commits/main)
[[https://img.shields.io/github/stars/drylikov/packets-and-peers?style=social]](https://github.com/drylikov/packets-and-peers/stargazers)

Networking in JavaScript is more than `fetch`. This is a field guide to the layer underneath: peer discovery, DHTs, torrents, WebRTC, mDNS, and raw packet handling — libraries, apps, and protocol implementations written in JavaScript or TypeScript, for Node.js and the browser. 72 entries and counting.

Entries are grouped by the job you need done. A few classics rely on native bindings or other languages; those are marked inline. Legacy projects are kept when they shaped the ecosystem, with pointers to their modern successors. Every link is checked weekly by CI.

## Contents

- [Apps & CLI](#apps--cli)
- [BitTorrent](#bittorrent)
- [WebRTC & Realtime](#webrtc--realtime)
- [Distributed Data & DHT](#distributed-data--dht)
- [Discovery & Local Network](#discovery--local-network)
- [Media & Casting](#media--casting)
- [Packets & Transports](#packets--transports)
- [WebTransport & HTTP/3](#webtransport--http3)
- [Utilities](#utilities)
- [Related Lists](#related-lists)

## Apps & CLI

Ship-ready tools. Mostly command line.

- [airpaste](https://github.com/mafintosh/airpaste) - Share text and files across your local network; peers auto-discovered via mDNS.
- [blecat](https://github.com/mafintosh/blecat) - A 1-to-1 network pipe over Bluetooth Low Energy.
- [deejay](https://github.com/mafintosh/deejay) - Music player that broadcasts to everyone on the same network.
- [dhtkv](https://github.com/maxogden/dhtkv) - CLI for storing arbitrary key/value data in the BitTorrent mainline DHT.
- [hyperpipe](https://github.com/mafintosh/hyperpipe) - Distributed input/output pipe.
- [hypervision](https://github.com/mafintosh/hypervision) - P2P television.
- [instant.io](https://github.com/webtorrent/instant.io) - Streaming file transfer over WebTorrent, right in the browser.
- [peercast](https://github.com/mafintosh/peercast) - Like peerflix, but for Chromecast.
- [peerflix](https://github.com/mafintosh/peerflix) - Streaming torrent client for Node.js.
- [peervisionary](https://github.com/mafintosh/peervisionary) - Stream P2P content over your local network.
- [peerwiki](https://github.com/mafintosh/peerwiki) - Browse all of Wikipedia over BitTorrent.
- [screencat](https://github.com/maxogden/screencat) - WebRTC screen-sharing app.
- [torrent-mount](https://github.com/mafintosh/torrent-mount) - Mount a torrent or magnet link as a filesystem in real time (FUSE).
- [webcat](https://github.com/mafintosh/webcat) - Pipe data across the web using WebRTC, authenticated with GitHub keys.
- [websocketd](https://github.com/joewalnes/websocketd) - Turn any stdin/stdout program into a WebSocket server. (Go, not JS — included for its universal usefulness.)

## BitTorrent

Clients, trackers, and wire-level building blocks.

- [bittorrent-dht](https://github.com/webtorrent/bittorrent-dht) - BitTorrent DHT protocol implementation.
- [bittorrent-protocol](https://github.com/webtorrent/bittorrent-protocol) - BitTorrent peer wire protocol implementation.
- [bittorrent-tracker](https://github.com/webtorrent/bittorrent-tracker) - BitTorrent tracker, both client and server.
- [magnet-uri](https://github.com/webtorrent/magnet-uri) - Parse a magnet URI into an object of keys and values.
- [torrent-discovery](https://github.com/webtorrent/torrent-discovery) - Discover BitTorrent and WebTorrent peers.
- [torrent-stream](https://github.com/mafintosh/torrent-stream) - Low-level streaming torrent engine that powers peerflix.
- [webtorrent](https://github.com/webtorrent/webtorrent) - BitTorrent over WebRTC; streaming torrent client for Node.js and the browser.

## WebRTC & Realtime

Data channels, media streams, signaling, and WebSockets.

- [peerjs](https://github.com/peers/peerjs) - Simple peer-to-peer WebRTC data and media connections, with a hosted signaling server.
- [rpc-websockets](https://github.com/elpheria/rpc-websockets) - JSON-RPC 2.0 over WebSockets for Node.js and the browser.
- [signalhub](https://github.com/mafintosh/signalhub) - Simple signaling server for coordinating WebRTC handshakes.
- [simple-peer](https://github.com/feross/simple-peer) - One-to-one WebRTC video, voice, and data channels with a Node.js stream API.
- [simple-websocket](https://github.com/feross/simple-websocket) - Minimal EventEmitter-style API for WebSockets.
- [trystero](https://github.com/dmotz/trystero) - Serverless WebRTC matchmaking via BitTorrent trackers, Nostr, IPFS, and more — no backend of your own.
- [webrtc-swarm](https://github.com/mafintosh/webrtc-swarm) - Create a swarm of peers connected over WebRTC, signaled through signalhub.
- [werift-webrtc](https://github.com/shinyoshiaki/werift-webrtc) - WebRTC implementation in pure TypeScript for Node.js (ICE, DTLS, SCTP, RTP).
- [ws](https://github.com/websockets/ws) - Fast, spec-compliant WebSocket client and server for Node.js.

## Distributed Data & DHT

Replicated logs, P2P databases, and the DHTs that connect peers.

- [dht-rpc](https://github.com/holepunchto/dht-rpc) - Make RPC calls over a [Kademlia](https://en.wikipedia.org/wiki/Kademlia)-based DHT.
- [discovery-swarm](https://github.com/mafintosh/discovery-swarm) - Find and connect to peers via [discovery-channel](https://github.com/maxogden/discovery-channel). Legacy; see [Hyperswarm](https://github.com/holepunchto/hyperswarm) for the modern successor.
- [etcdjs](https://github.com/mafintosh/etcdjs) - Low-level etcd v2 client with failover support.
- [gun](https://github.com/amark/gun) - Realtime, decentralized, offline-first graph database.
- [helia](https://github.com/ipfs/helia) - Modern, lean IPFS implementation in TypeScript; the successor to js-ipfs.
- [hypercore](https://github.com/holepunchto/hypercore) - Secure, distributed append-only log; the building block of the Holepunch stack.
- [hyperdb](https://github.com/holepunchto/hyperdb) - P2P-first database, revived under Holepunch.
- [hyperdht](https://github.com/holepunchto/hyperdht) - The DHT powering Hyperswarm, with NAT holepunching built in.
- [hyperswarm](https://github.com/holepunchto/hyperswarm) - Distributed networking stack for finding and connecting to peers over a DHT.
- [k-bucket](https://github.com/tristanls/k-bucket) - Kademlia DHT k-bucket implemented as a binary tree.
- [k-rpc](https://github.com/mafintosh/k-rpc) - Implementation of the k-rpc protocol used by the BitTorrent DHT. Also see [k-rpc-socket](https://github.com/mafintosh/k-rpc-socket).
- [kubo-rpc-client](https://github.com/ipfs/js-kubo-rpc-client) - Client for the Kubo (IPFS) RPC API; replaces the deprecated ipfs-http-client / js-ipfs-api.
- [libp2p](https://github.com/libp2p/js-libp2p) - Modular peer-to-peer networking stack: transports, discovery, pubsub, NAT traversal.
- [mutex-server](https://github.com/samchon/mutex-server) - Network-level critical sections: mutexes and semaphores over WebSockets.

## Discovery & Local Network

Find peers and services without a server in the middle.

- [airswarm](https://github.com/mafintosh/airswarm) - Network swarm that auto-discovers peers via multicast DNS.
- [bonjour](https://github.com/watson/bonjour) - Bonjour/Zeroconf protocol implementation.
- [ciao](https://github.com/homebridge/ciao) - RFC 6762/6763-compliant mDNS service discovery in pure TypeScript.
- [dns-discovery](https://github.com/mafintosh/dns-discovery) - Discover peers using regular DNS and multicast DNS.
- [mdns](https://github.com/agnat/node_mdns) - mDNS/Zeroconf/Bonjour service discovery (native bindings).
- [multicast-dns](https://github.com/mafintosh/multicast-dns) - Low-level multicast DNS implementation.
- [polo](https://github.com/mafintosh/polo) - Zero-configuration service discovery.

## Media & Casting

AirPlay, Chromecast, RTSP, and live streaming.

- [airplay-server](https://github.com/watson/airplay-server) - Low-level AirPlay server.
- [castv2](https://github.com/thibauts/node-castv2) - Chromecast CASTV2 protocol implementation.
- [chromecast-player](https://github.com/xat/chromecast-player) - Simple Chromecast player.
- [peervision](https://github.com/mafintosh/peervision) - Live P2P streaming protocol.
- [rtsp-server](https://github.com/watson/rtsp-server) - Low-level module for building RTSP servers.
- [rtsp-stream](https://github.com/watson/rtsp-stream) - Transport-agnostic RTSP serial multiplexer.

## Packets & Transports

Byte-level encoders and decoders for DNS, IP, UDP, and uTP.

- [dns-packet](https://github.com/mafintosh/dns-packet) - Encode and decode DNS packets (abstract-encoding compliant).
- [dns-socket](https://github.com/mafintosh/dns-socket) - Tiny DNS server/client socket over UDP; pairs with dns-packet.
- [ip-packet](https://github.com/mafintosh/ip-packet) - Encode and decode raw IP packets.
- [udp-packet](https://www.npmjs.com/package/udp-packet) - Encode and decode raw UDP packets. (npm only — the GitHub repo was removed.)
- [utp-native](https://github.com/mafintosh/utp-native) - uTP (Micro Transport Protocol): TCP-like reliability over UDP (native bindings).

## WebTransport & HTTP/3

Next-generation multiplexed streams, datagrams, and QUIC/HTTP/3 transport for Node.js and the browser.

- [http3](https://github.com/currentspace/http3) - HTTP/3 server and client over QUIC/UDP with HTTP/2 fallback and WASM runtime.
- [quico](https://github.com/colocohen/quico) - Pure JavaScript implementation of QUIC, HTTP/3, and WebTransport without native code.
- [webtransport](https://github.com/fails-components/webtransport) - WebTransport client and server for Node.js with browser ponyfill/polyfill.

## Utilities

Small tools that solve one narrow problem.

- [geocode-wifi](https://github.com/watson/geocode-wifi) - Resolve latitude/longitude from nearby Wi-Fi access points.
- [hash-to-port](https://github.com/mafintosh/hash-to-port) - Hash any value to a valid port number.
- [ipp-printer](https://github.com/watson/ipp-printer) - Create an IPP printer on your network.
- [network-address](https://github.com/mafintosh/network-address) - Get the local network address of your machine.
- [network-simulator](https://www.npmjs.com/package/network-simulator) - Simulate a low-level computer network. (npm only — the GitHub repo was removed.)
- [wifi-triangulate](https://github.com/watson/wifi-triangulate) - Estimate your position on Earth from nearby Wi-Fi access points.

## Related Lists

- [awesome](https://github.com/sindresorhus/awesome) - The root of all awesome lists.
- [awesome-nodejs](https://github.com/sindresorhus/awesome-nodejs) - Delightful Node.js packages and resources.
- [awesome-peer-to-peer](https://github.com/kgryte/awesome-peer-to-peer) - Peer-to-peer resources.
- [awesome-decentralized](https://github.com/decentropy/awesome-decentralized) - Decentralized, P2P, and distributed platforms.
- [awesome-rtc](https://github.com/rtckit/awesome-rtc) - Real-time communication: WebRTC stacks, servers, and tooling.

## Contributing

Contributions welcome! Read [CONTRIBUTING.md](CONTRIBUTING.md) — one link per PR, short descriptions, alphabetical order. Questions and ideas are welcome in [Discussions](https://github.com/drylikov/packets-and-peers/discussions).

## Support

If this list saves you an hour of digging, give it a star — it helps other developers find it.

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
