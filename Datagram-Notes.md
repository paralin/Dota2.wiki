Here are my notes on the Steam Datagram protocol.

## Network Config

When the DOTA 2 client launches it fetches the [Network Config](http://cdn.dota2.com/apps/sdr/network_config.json) from the CDN. It also attempts to load / write the config to a cached file at `dota 2 beta/platform/config/network_config.json`. 

Here is a snapshot of the network config as of 6/20/2015:

``` json
{
	"revision": 14,
	"data_centers": {
		"vie": {
			"lat": 48.12,
			"lon": 16.22,
			"address_ranges": [
				"146.66.155.16-146.66.155.175",
				"185.25.182.20-185.25.182.179"
			]
		},
		"gru": {
			"lat": -23.532891,
			"lon": -46.642251,
			"address_ranges": [
				"205.185.194.20-205.185.194.179"
			]
		},
		"syd": {
			"lat": 33.859972,
			"lon": 151.211111,
			"address_ranges": [
				"103.10.125.20-103.10.125.179"
			]
		},
		"lux": {
			"lat": 52.523405,
			"lon": 13.4114,
			"address_ranges": [
				"146.66.152.16-146.66.152.175",
				"146.66.152.181-146.66.153.244",
				"146.66.158.20-146.66.159.242"
			]
		},
		"iad": {
			"lat": 39.00622,
			"lon": -77.428599,
			"address_ranges": [
				"208.78.164.180-208.78.165.243",
				"208.78.166.20-208.78.166.179"
			]
		},
		"sto": {
			"lat": 55.75,
			"lon": 37.616667,
			"address_ranges": [
				"146.66.156.20-146.66.157.83",
				"146.66.157.85-146.66.157.244",
				"185.25.180.20-185.25.181.243"
			]
		},
		"eat": {
			"lat": 47.6052,
			"lon": -122.17,
			"address_ranges": [
				"192.69.96.20-192.69.97.243"
			]
		},
		"sgp": {
			"lat": 1.283333,
			"lon": 103.833333,
			"address_ranges": [
				"103.28.54.16-103.28.54.175",
				"103.28.54.181-103.28.55.244"
			]
		},
		"dxb": {
			"lat": 25.25,
			"lon": 55.3,
			"address_ranges": [
				"185.25.183.20-185.25.183.179"
			]
		}
	},
	"routing_clusters": {
		"eat": { "addresses": [ "192.69.97.251:27015-27050" ] },
		"tuk": { "addresses": [ "208.64.200.252:27015-27050" ] },
		"sea": {
			"addresses": [
				"205.196.6.134:27015-27050",
				"205.196.6.135:27015-27050"
			]
		},
		"lax": { "addresses": [ "162.254.195.70:27015-27050" ] },
		"ord": { "addresses": [ "162.254.193.70:27015-27050" ] },
		"iad": {
			"addresses": [
				"162.254.192.70:27015-27050",
				"162.254.192.71:27015-27050",
				"162.254.192.72:27015-27050"
			]
		}
	}
}
```

## Message Format

All messages are a ESteamDatagramMsgID, then length. Any of the protobufs named after ESteamDatagramMsgIDs can then be directly parsed after the length prefix.

### DatagramDataRouterToClient

Minimum length 12 bytes.

This message can contain an embedded stats message (StatsRouterToClient). 

Bit list:

```
1 - If this & 2 -> contains an embedded StatsRouterToClient protobuf.
2 - (buf[2] | 0x100u) if 1 -> 
somewhere in here a varint stats message size
7-10 - Session cookie (4 byte word)
11 - If this & 0x80u != 0 -> varint-encoded channel number (not supported yet by the client)
12 - 
```