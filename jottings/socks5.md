# 随记：SOCKS5 协议

## 实验

### 检查 ATYP=DOMAINNAME 支持情况

127.0.0.1:7890 (无认证)

```console
$ python3 -c 'import socket,sys;d=sys.argv[1].encode();s=socket.create_connection((sys.argv[3],int(sys.argv[4])));s.sendall(b"\5\1\0");assert s.recv(2)==b"\5\0";s.sendall(b"\5\1\0\3"+bytes([len(d)])+d+int(sys.argv[2]).to_bytes(2,"big"));print(s.recv(2)[1])' example.com 80 127.0.0.1 7890
0
```

user:pass@127.0.0.1:7890

```console
$ python3 -c 'import socket,sys;d=sys.argv[1].encode();u,p=sys.argv[5].encode(),sys.argv[6].encode();s=socket.create_connection((sys.argv[3],int(sys.argv[4])));s.sendall(b"\5\1\2");assert s.recv(2)==b"\5\2";s.sendall(b"\1"+bytes([len(u)])+u+bytes([len(p)])+p);assert s.recv(2)==b"\1\0";s.sendall(b"\5\1\0\3"+bytes([len(d)])+d+int(sys.argv[2]).to_bytes(2,"big"));print(s.recv(2)[1])' example.com 80 127.0.0.1 7890 user pass
0
```

输出 0：认证通过，且服务端接受域名目标。

### 检查 UDP ASSOCIATE 支持情况

127.0.0.1:7890 (无认证)

```console
$ python3 -c 'import socket,sys;s=socket.create_connection((sys.argv[1],int(sys.argv[2])));s.sendall(b"\5\1\0");assert s.recv(2)==b"\5\0";s.sendall(b"\5\3\0\1"+b"\0"*6);print(s.recv(2)[1])' 127.0.0.1 7890
0
```

user:pass@127.0.0.1:7890

```console
$ python3 -c 'import socket,sys;u,p=sys.argv[3].encode(),sys.argv[4].encode();s=socket.create_connection((sys.argv[1],int(sys.argv[2])));s.sendall(b"\5\1\2");assert s.recv(2)==b"\5\2";s.sendall(b"\1"+bytes([len(u)])+u+bytes([len(p)])+p);assert s.recv(2)==b"\1\0";s.sendall(b"\5\3\0\1"+b"\0"*6);print(s.recv(2)[1])' 127.0.0.1 7890 user pass
0
```

输出 0: 认证通过，且 UDP 可用。
