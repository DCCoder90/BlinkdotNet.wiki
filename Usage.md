## Example Usage getting camera details
`IBlinkApiClient client = new BlinkApiClient("BLINKEMAIL","BLINKPASSWORD");`

`var networks = await client.GetNetworks();`

`var networkId = await networks.networks.First().id;`

`var cameras = await client.GetCameras(networkId).devicestatus;`