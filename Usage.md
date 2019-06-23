# API List

* [status](https://github.com/metahashorg/Node-InfrastructureTorrent/wiki/Usage#status)
* [get-count-blocks](https://github.com/metahashorg/Node-InfrastructureTorrent/wiki/Usage#get-count-blocks)
* [get-statistic](https://github.com/metahashorg/Node-InfrastructureTorrent/wiki/Usage#get-statistic)

# API Reference

## status
Метод возвращает текущий статус торрент ноды.
### Parameters
none
### Returns
`result` - ok/error

`version` - torrent_node version

`git_hash` - torrent_node git_hash
### Example
```shell
// Request
curl -X POST --data '{"id":1,"method":"status"}' 52.221.238.117:5795/status

// Result
{
	"result": "ok",
	"version": "0.92",
	"git_hash": "0c2e3659f2057148e4ac65f35cce655dcb6ef420"
}
```

## get-count-blocks
Метод возвращает количество блоков в блокчейн.
### Parameters
none
### Returns
`count_blocks` - count blocks

### Example
```shell
// Request
curl -s -X POST --data '{"id":1, "version":"1.0.0", "method":"get-count-blocks"}' 172.104.157.248:5795

// Result
{
	"id": 1,
	"result": {
		"count_blocks": 929351
	}
}
```

## get-statistic
Метод возвращает статистические данные по данной торрент ноде.
### Parameters
none
### Returns
`result` - ?

`proc` - ?

`memory` - ? размер всей памяти? свободной??

`connections` - ? число соединений?
### Example
```shell
// Request
curl 139.162.171.234:5795/get-statistic

// Result
{
	"result": 46742,
	"proc": 1.09,
	"memory": "4516171776",
	"connections": 52023
}
```