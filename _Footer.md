# getBlockData

import http.client

conn = http.client.HTTPConnection("localhost:8099")

headers = {
    'content-type': "application/json",
    }

conn.request("GET", "/block/getBlockData", headers=headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))


# Generate Block
import http.client

conn = http.client.HTTPConnection("localhost:8099")

headers = {
    '192.168.110.116': "8900",
    'cache-control': "no-cache",
    'postman-token': "4ccb942f-444d-66d9-d042-818308b8dd0f"
    }

conn.request("GET", "/block/generateBlock", headers=headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8")) 


# new transaction
import http.client

conn = http.client.HTTPConnection("localhost:8099")

payload = "[\n    {\n        \"sender\": \"TemperatureSensor\",\n        \"amount\": \"26\",\n        \"receiver\": \"AirConditioner\"\n    },\n    {\n        \"sender\": \"TemperatureSensor\",\n        \"amount\": \"1016\",\n        \"receiver\": \"MainController\"\n    }\n]"

headers = {
    'content-type': "application/json;charset=utf-8",
    'cache-control': "no-cache",
    'postman-token': "d6c4f1e3-a6c9-45f1-c241-9c188af00272"
    }

conn.request("POST", "/block/newtx", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))

