<h1 align="center">
    🎯 Goals for Embellisher App
</h1>

<p align="center">    
    <b>During Google Summer of Code 2024, I focused on the following deliverables.</b>
</p>

## 📦 Deliverables

<div align="justify">

- [x] **1. Slash Command Interface:** Enables users to emojify and embellish their plain text messages using **`/embellish`** slash command.
- [x] **2. Interactive Notified Messages:** The LLM generated response is notified with block action buttons to perform forward, edit, redo and send operations.
- [x] **3. Forward Functionality:** Provides an interactive modal with an input field, to enter a channel name where a user wants to inject the LLM-generated response.
- [x] **4. Edit and Send Functionality:** Provides an interactive edit modal that allows users to edit the generated response and send it into the current channel.
- [x] **5. Redo Functionality:** Allows users to regenerate the LLM response using the redo modal to adjust the level of emojification and to provide any additional instruction prompts as needed.
- [x] **6. Model Selection Settings:** Enables users to select a model from the various in-house LLMs available for message embellishment. Alternatively, users can also provide access to their own LLM APIs in the app settings.
- [x] **7. Use-case Selection Settings:** Allows users to choose from a variety of use cases based on their communication needs, such as event promotions, marketing and sales, or customer support. Consequently, the app internally selects the appropriate prompts for the chosen use case.
- [x] **8. Subcommand Interface:** The **`/embellish model`** and **`/embellish help`** subcommands inform users of the current model in use and provide a brief overview of the app's functionality, respectively.
- [x] **9. On Installation Message:** When users install the Embellisher app from the marketplace, they are introduced to the app by our bot. The welcome message explains the basics of the app, outlines the setup requirements, and provides guidance on how to get started.

</div>

## 🎁 Extras

<div align="justify">

- [ ] **1. LLM Response Streaming:** Modification of the LLM inference handler to allow streamed response generation at the client side.
- [ ] **2. Marketplace Deployment:** Publish the Embellisher App on the Rocket.Chat Apps Marketplace.

</div>