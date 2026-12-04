# Types

- There are two main kinds of front end system design questions: (1) Applications and (2) UI components.

# Applications

Designing applications for front end system design interviews will feel similar to general Software Engineering system design interviews, and in fact, the questions are highly similar. However, instead of talking about distributed systems, focus on how things work within the client; discuss the application architecture and how it can communicate with the server.

**Each web app has its own unique challenges and certain topics matter more than others**. For example, for an e-commerce marketplace, search engine optimization (SEO) and performance are extremely important because they have a direct impact on sales. On the other hand, a messaging app isn't meant to be indexable by search engines and it's therefore not meaningful to discuss SEO. Instead, candidates should spend more time on real-time communication protocols, which directly affects the core value proposition of the app.

    Extremely Important

    Let the product category decide which deep-dive topics matter
    Before diving into optimizations, identify the one or two axes that define the product: SEO and performance for commerce and content sites, real-time protocols for chat and collaboration, and media streaming for video. Applying a generic checklist to every question is a reliable way to run out of time on the topics that actually matter.

| Application             | Examples                                          | Important Features                                           | Important Topics                                                      |
| ----------------------- | ------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------- |
| News feed               | Facebook, Twitter                                 | Feed list, Feed interactions, Post composer                  | Pagination approaches, Performance                                    |
| Messaging/Chat          | Messenger, Slack, Discord                         | Real-time messaging                                          | Real-time communication protocols                                     |
| E-commerce marketplaces | Amazon, eBay                                      | Product listing pages, Product detail pages, Cart & Checkout | SEO, Performance                                                      |
| Photo sharing           | Instagram, Flickr, Google Photos                  | Photos browsing, Photos editing, Photos uploading            | Media optimization                                                    |
| Travel booking          | Airbnb, Skyscanner                                | Search UI, Search results, Booking UI                        | SEO, Performance                                                      |
| Video streaming         | Netflix, YouTube                                  | Video player, Video streaming                                | Streaming implementation                                              |
| Pinterest               | Pinterest                                         | Masonry layout implementation                                | Media optimizations                                                   |
| Collaborative apps      | Google Docs, Google Sheets, Google Slides, Notion | Real-time collaboration                                      | Real-time collaboration protocols, Conflict resolution, State syncing |
| Email client            | Outlook, Apple Mail, Gmail                        | Mailbox syncing, Mailbox UI, Email composer                  | App state, Offline usage                                              |
| Drawing                 | Figma, Excalidraw, Canva                          | Canvas, Client state/data model, State management            | Canvas rendering implementation                                       |
| Maps                    | Google Maps, Apple Maps, Foursquare City Guide    | Map rendering, Displaying locations                          | Map rendering and interactions                                        |
| File storage            | Google Drive, Dropbox                             | File uploading, File downloading, File explorer              | Uploading experience                                                  |
| Video conferencing      | Zoom, Google Meet                                 | Video streaming, Various viewing modes                       | Video streaming, Performance                                          |
| Ridesharing             | Uber, Lyft                                        | Trip booking                                                 | App state                                                             |
| Music streaming         | Spotify, Apple Music                              | Audio streaming, Music player UI, Playlists UI               | Media streaming, App state                                            |
| Games                   | Tetris, Snake                                     | Game state, Game loop, Game logic                            | Same as features                                                      |

# UI components

It is an expectation of Front End Engineers to be able to build the various UI components needed by an application. Some UI components can be easy to build (e.g. text, button, badge, etc), while others can be much more complex (autocomplete, dropdown, modal, etc) because it involves more interactions, components, and stricter accessibility requirements. Most of the time, if you are asked to design a UI component, it would be from the latter category.

    UI component prompts almost always target the interaction-heavy, accessibility-heavy set

    Expect autocomplete, modal, dropdown, date picker, or rich editor rather than a styled button. Preparation for these components should emphasize keyboard navigation, focus management, and ARIA semantics alongside the visible behavior.

**To approach system design for UI components, determine the subcomponents of the components, define the external-facing API of the component (what options/props the component should accept), describe the internal component state, API between the subcomponents (if relevant), then dive into optimizations and considerations for performance, accessibility, user experience, security, etc., where relevant.**

You might have to write a **small amount of code** for one or more of the following purposes:

- Describe the component hierarchy
- Describe the shape of the component state
- Explain some non-trivial logic within the component

### Customizing theming

You will most certainly be expected to design a way for users of the component (developers) to customize the component appearance.

Examples

Examples of UI components asked during front end system design interviews:

- Design an autocomplete component
- Design a dropdown menu component
- Design an image carousel
- Design an embeddable poll widget
- Design a rich text editor
- Design a modal component
- Design a data table with sorting and pagination
- Design a date picker
- Design a multiselect component
