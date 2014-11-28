### 定义`.proto`文件

选项：`cc_generic_services` 需设置为true，不然不会生成Service的相关C++接口，虽然文档里说从`2.3.0`版本起RPC的实现应该不依赖与这些生成的代码，但由于为了兼容以前的版本保留了这个功能并引入了选项控制的方式，该选项默认为true，但在实际使用中发现不设置为true是不会生成Service接口的相关代码（C++）。

```protobuf
package tutorial;

option cc_generic_services = true;

message EchoRequest {
  required string message = 1;
};

message EchoResponse {
  required string response = 1;
};

service EchoService {
  rpc Echo(EchoRequest) returns (EchoResponse);
};
```