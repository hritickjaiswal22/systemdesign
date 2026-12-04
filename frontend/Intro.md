# Intro

- Unlike coding and quiz questions, system design interviews are open-ended style interviews where there are no right answers.
- Candidates are given a vague problem or scenario and they are expected to work with the interviewer to answer the question by coming up with a suitable software design on a whiteboard
- In many ways, system design interviews are similar to the process at certain companies where engineers write technical design documents to outline the possible approaches to a project they are working on, explain technical decisions, and discuss tradeoffs with coworkers except that time is limited (around 30-60 minutes).
- Front end system design interviews are slightly different – there's more emphasis on what goes on in the client and the API details between clients and servers, as opposed to what goes on in the back end

| Aspect                                   | Front end                                                         |
| :--------------------------------------- | :---------------------------------------------------------------- |
| Gather requirements                      | Required                                                          |
| Architecture / High-level entities       | Components within the client (View, Store, Networking layer)      |
| Rendering Strategy                       | CSR, SSR, SSG, Streaming                                          |
| Back-of-the-envelope capacity estimation | Not required                                                      |
| Data model                               | Application state and Server State                                |
| Not important (Can treat as a black box) | Server                                                            |
| Type of APIs between components          | Between server and client (HTTP, WebSocket)                       |
| Type of APIs between components          | Events / actions between client-side components                   |
| Deep dives / focus areas                 | Performance, User Experience, Accessibility, Internationalization |

Note - All of them are important and this is the framework or skeleton that you would say
