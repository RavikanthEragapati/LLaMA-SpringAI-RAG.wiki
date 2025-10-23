# First what's a Protocol?

* A protocol is a standardized set of rules and guidelines that govern how two or more devices communicate with each other.
* Protocols ensure consistency and efficiency in data transmission, and without them, devices would not be able to understand one another.

__Example:__ Simple "Over-Out" protocol:
In movies when talking on a walkie-talkie (half-duplex system), you might have heard Alice say "Over" at the end of each message indicating Alice is done transmitting and is waiting for response from Bob - At the end of conversation they say "Out" to indicate they are done with the conversation.

Without this simple protocol in place both parties might try to transmit and they both will hear static because a half-duplex system can only transmit or receive at any one time, not both simultaneously

# Let's see Transmission Control Protocol (TCP) first!

* TCP is a core protocol of the Internet Protocol Suite.
* It provides reliable, ordered, and error-checked delivery of data between applications running on hosts communicating via an IP network.
* TCP establishes a connection using a three-way handshake (SYN, SYN-ACK, ACK).
* Data is transmitted in segments, and each segment is acknowledged by the receiver.
* If segments are lost or corrupted, TCP will retransmit them.
* TCP ensures that data arrives in order and without duplication.

![image](https://github.discoverfinancial.com/keragap/LLaMA-SpringAI-RAG/assets/24700/763f0ab8-63b1-40ce-9f9d-cb41afb3a97d)


__Example:__
When you load a website, your browser and the server use TCP to ensure all parts of the webpage arrive correctly and in order.

# Now Model Context Protocol (MCP)!

* MCP is a protocol designed for exchanging context and model information between systems, often used in AI and machine learning applications.
* It standardizes how models, their metadata, and context are shared, making integration between different platforms easier.
* MCP defines message formats, context handling, and negotiation rules for model serving and inference.
* It ensures that both sender and receiver understand the model's requirements, inputs, and outputs.

![image](https://github.discoverfinancial.com/keragap/LLaMA-SpringAI-RAG/assets/24700/a0d8240e-f147-4559-a1ef-7776794d5606)


__Example:__
A client requests inference from a model server using MCP, providing context (like user preferences or environment data). The server responds with predictions, ensuring both sides interpret the data consistently.






Please see my other code Repo Wiki, please visit [Model Context Protocol](https://github.com/RavikanthEragapati/mybuz-mcp-server/wiki#model-context-protocol-mcp)


Understand MCP protocol here at https://modelcontextprotocol.io/docs/getting-started/intro


# Testing and Inspecting MCP server Tools, Resources, Prompts developed

https://github.com/modelcontextprotocol/inspector

``` cmd
  npx @modelcontextprotocol/inspector
```

Open Browser and visit http://localhost:6274/


# Next

Use Brave MCP service to search the internet and augmente the search results to Prompt before sending it to LLM
https://brave.com/search/api/