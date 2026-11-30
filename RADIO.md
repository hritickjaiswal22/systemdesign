# RADIO (or RDAIO)

Start by understanding the Requirements, defining the high level Architecture and the Data model. Then define the Interfaces between the components in the product and talk about any Optimizations or dive deep into specific areas which require special attention.

- **Requirements exploration**: Understand the problem thoroughly and determine the scope by asking a number of clarifying questions
- **Architecture / high-level design**: Identify the key components of the product and how they are related to each other
- **Data model / core entities**: Describe the core entities and its data – the fields each entity contains and which component(s) they belong to
- **Interface definition (API)**: Define the interface (API) between components in the product, functionality of each API, their parameters and responses
- **Optimizations and deep dive**: Discuss possible optimization opportunities and specific areas of interest when building the product

## Requirements exploration

**Objective**: Understand the problem thoroughly and determine the scope by asking a number of clarifying questions.

**Recommended duration**: Not more than 10% of the session.

System design interview questions are open-ended in nature and are usually vague and under-specified on purpose. **You are required to dig deeper and clarify ambiguities in the problem by asking useful questions. Treat your interviewer as a product manager you are working with on a new project**, ask enough questions so that you know what problems you are trying to solve and what you need to build.

No two system design interview experiences will be the same even if you are given the same problem. **Interviewers have different backgrounds and might prioritize different aspects of the system. Take this chance to find out what they are most interested in and plan your answers accordingly**.

**(Note) - Answering for the interviewer is important NOT FOR THE interview question**

Some general questions you should get answers to before moving on to the next part of the interview

### What are the main use cases we should be focusing on?

Imagine you were asked to "Design Facebook". Facebook is a huge platform, there's news feed, profiles, friends, groups, stories, and more. Which parts of Facebook should you focus on? The interviewer has the answer in mind but wants you to find out by asking questions. **Typically you should focus on the most unique aspects of the product, the features which define it**. For Facebook, it would be the news feed, pagination of the feed, and creating new posts. For YouTube, it would be the video-watching experience. The important areas for other types of products can be found in the types.

### What are the functional requirements and non-functional requirements? (This whole section is extremely important and should be well followed)

Firstly, what are functional and non-functional requirements?

- Functional requirements: Basic requirements of the product such that the product cannot function without them. This is usually whether a user can complete the core flows correctly.
- Non-functional requirements: Requirements that are viewed as improvements to the product, but not strictly required for the product to be usable, i.e. the product can still be used without these. These include performance (how fast the page loads, how fast an interaction takes), scalability (how many items can be present on the page before the page slows to a crawl), good user experience, etc.

There are two ways you can get the answer to this question:

1. Take the initiative to list out what you think are the requirements and get feedback and alignment from the interviewer (Preferred).
2. Ask the interviewer directly. However, most of the time they'd want you to define them. Even if they give you an answer, it won't be too detailed.

At the very least, your design has to meet the functional requirements. After meeting all the functional requirements, move on to talk about how to fulfill the non-functional requirements.

### Other possible questions (All Non-functional requirements)

- What devices/platforms (desktop/tablet/mobile) need to be supported?
- Who are the main users of the product?
- Will the app be used offline?
- What are the performance requirements, if any? Performance requirements typically fall under non-functional requirements.

## Architecture / high-level design

**Objective**: Identify the key components of the product and how they are related to each other.

**Recommended duration**: Roughly 20% of the session.

With the requirements in mind, we can move on to the architecture design proper. Your next task is to come up with a product/system architecture by identifying the key components of the product, how the components interact with each other, and how they are related. Remember to focus on the client-side architecture, not the back end.

    Treat the server as a black box unless the question demands otherwise

    Front end system design evaluates how you structure the client and its API boundary. Drifting into database schemas, load balancers, or microservice topology consumes time the interviewer wanted you to spend on rendering, state, and data flow in the browser.

## Typical components/modules

Examples of components/modules which are commonly found in the high-level design of front end apps:

- **Server**: In front end system design interviews, we can treat the server as a **black box** and assume it exposes some APIs you can call via HTTP / GraphQL / WebSockets.

- **View layer**: This represents what the user sees and interacts with and usually contains smaller subviews within it as well as local state. In modern web applications, the view layer is implemented using JavaScript frameworks like React, Vue, or Svelte components. View is responsible for presentation and local interaction state, and that cross-cutting data (shared between multiple views) should live in the store/model layer.

- **Store/model layer**: This is where the application's data and derived state live. The store manages cross-cutting data such as user profile, authentication, app layout state (e.g. whether the sidebar is open), shared domain data, etc.. Modern approaches favor unidirectional data flow and reactive state management, implemented with state management libraries like Redux Toolkit, Zustand, Jotai, or MobX.

- **Data access layer**: The front end interacts with this layer through a typed data access layer (e.g., React Query, tRPC, Apollo Client) that handles fetching, caching, and error management. This abstraction allows the client to consume APIs without being tightly coupled to data origin and associated implementation details. An application can start introducing offline storage with periodic background syncing and this is the only layer that is affected. The other layers above do not care about where the data comes from.

Other things to consider when defining the responsibilities of components:

- **Separation of concerns**: Components are meant to be modular and serve to encapsulate a set of functionality and data. Consider the purpose/functionality of each component, what data it should contain and how it can service the rest of the system (what it can do for the other components).

- **Where computation should occur**: If some amount of computation is needed (e.g. filtering of results given a search term, calculating the total amount for a cart), should the work be done on the server or the client? There are tradeoffs to each approach and the deciding which depends on both the product and context.

## Data model

Objective: Describe the various data entities, the fields they contain and which component(s) they belong to.

Recommended duration: Roughly 10% of the session.

- Server-originated data
- Client-originated data

## Interface definition (API)

Objective: Define the interface between components in the product, functionality of the various APIs, **their parameters and responses**.

Recommended duration: Roughly 20% of the session.

## Server-client communication

Here are the major server-client communication mechanisms:

- HTTP: HTTP is the foundation of the web. The client sends a request to a specific URL, and the server responds with data or a document. Each exchange is stateless, meaning the server does not remember previous requests and clients authenticate/identify themselves using session cookies. Most modern HTTP APIs are structured using RESTful conventions. HTTP/REST is the most common server-client communication mechanism you will encounter in system design interviews.

- WebSockets: WebSockets create a persistent, bidirectional channel between client and server after an initial HTTP handshake. Once open, both sides can send messages at any time without reopening new connections. This makes them ideal for real-time apps such as chats, games, live dashboards, or collaborative editing tools.

- Server-Sent Events: SSE allows the server to push a continuous stream of updates to the client over a single long-lived HTTP connection. The client can't send messages back on the same channel, making it one-way (server → client). It's simpler than WebSockets and well-suited for live notifications, stock tickers, or streaming logs.

- (Not important at all)Long polling: Long polling is not a protocol, it's more of a technique to simulate real-time updates over standard HTTP. The client sends a request and the server holds it open until new data is available, then returns a response. The client immediately reopens another request. Although inefficient compared to WebSockets, it works when persistent connections aren't available. With better alternatives like WebSockets and SSE, long polling is rarely used these days.

- GraphQL: GraphQL uses HTTP to let clients request exactly the data they need with a single query. The server interprets the query and returns structured JSON matching the client’s shape. It reduces over-fetching and under-fetching problems common with REST APIs. In interviews, it is unlikely that you will encounter any systems that can only be solved with GraphQL.

- WebRTC: WebRTC is a peer-to-peer communication protocol designed for low-latency media and data transfer (e.g., video calls, file sharing). It typically uses a signaling server for connection setup, thereafter data is transmitted directly between clients, without going through the server. WebRTC is used to solve very specific problems.

**Most of the time, front end system design interviews will only require knowledge of HTTP, WebSockets and SSE mechanisms.**

## Inter-client communication

Communication between modules in a web client, especially those built with modern frameworks, primarily involves mechanisms for state management, event broadcasting, and direct interaction:

- Props and callbacks

- Store dispatching actions

- Publish/subscribe via event listeners

## UI components API design

In the context of designing UI components, the "Interface" refers to component props. Discuss the props for each component (parent and children), which tend to fall under one of these categories:

- Data props: These provide the data that the component needs to render, e.g. name, title
- Event or callback props: Functions passed down so the child can notify the parent of an event or request an action, e.g. onClick, onSubmit
- Configuration or behavior props: Customize how the component behaves without changing its data, e.g. isOpen, isDisabled, timeout, maxResults
- Styling and presentation props: These influence visual output or layout, e.g. className, style, color, size
  Render function or slot props: These invert control and let the parent decide how to render certain parts, e.g. render

**In interviews, unless you are asked to design a component (e.g. Autocomplete, Modal dialog, Dropdown Menu) or a component makes up the main part of the product (e.g. Pinterest's masonry grid, a fairly complex component), you shouldn't need to spend time on component API design**.
