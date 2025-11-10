Welcome to the HW1_Calculator wiki!

## our goal 
The primary goal of this application is to allow multiple clients to perform basic arithmetic operations concurrently.

Concurrency: The server utilizes a Java ThreadPool (ExecutorService) to handle up to 10 concurrent client connections, ensuring scalability and efficiency.

Core Functions: Supports Addition, Subtraction, Multiplication, and Division.

Reliability: Implements an ASCII-based Semantic Protocol for reliable communication and clear error reporting. 

## communication protocol
The system uses a custom protocol where the server sends a structured response that clearly separates the status code, the error type, and the body message

### Command Protocol(Client to Server)
The client sends a single, space-separated string

[OPCODE] [Operand1] [Operand2]

```
System.out.println("계산식 입력 >>");
String outputMessage = stin.readLine(); // 계산식 입력
if(outputMessage.equalsIgnoreCase("bye")) {
    out.write(outputMessage + "\n");
    out.flush();
    break;
}
				
out.write(outputMessage + "\n");
out.flush(); // 서버로 보낸다. 
```

### Response protocol(server to Client)
The server response is a single line, separated by |

[Status Code]|[Semantic Tag]|[Body Message]

```
public static String buildResponse(int statusCode, String semanticTag, String bodyMessage) {
    return statusCode + "|" + semanticTag + "|" + bodyMessage; // 응답 프로토콜 정의
}

buildResponse(405, "UNSPPORTED_OP", "unsupported operation (" + opcode + ")");
```

## configuration 
The client reads server IP and Port information from an external text file (server_info.dat)

```
try(BufferedReader reader = new BufferedReader(new FileReader(filename))){
    String ip = reader.readLine(); // 읽어오기
    String portStr = reader.readLine(); // 읽어오기
```