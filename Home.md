<h1 align="center">
    <a href="https://github.com/RocketChat/Apps.Emoji.Embellisher">Embellisher App</a> for <a href="https://rocket.chat">Rocket.Chat</a>
</h1>

<div align="center">
    <img width="630" alt="logo" src="https://github.com/RocketChat/Apps.Emoji.Embellisher/assets/107111616/fbc9f248-9b0e-4773-8621-8260d8759412">
</div>

<p align="justify">

During **Google Summer of Code 2024**, I worked on the AI Emoji Embellisher App for Rocket.Chat. This app provides open-source LLM integrations for Rocket.Chat, allowing users to transform plain text messages into emojified and embellished text within Rocket.Chat channels.

This wiki is used to maintain a summary report of my GSoC work and as a quick guide for future GSoC aspirants.
</p>

## 📝 Project Abstract
<p align="justify">
Text embellishment is a natural language generation problem that aims to enhance the lexical and syntactic complexity of a text while retaining the same semantic information and meaning. This is often achieved by incorporating emojis, punctuation, and additional details to make the text more interesting and engaging. This wiki delves into the implementation details of the Embellisher App for Rocket.Chat. This app will enable users to generate emojified / embellished text messages from plain text messages they enter in the message box using open-source LLMs. Upon generation, the user will be notified with an interactive message that only the sender can see. Using the interactive action button, the user can copy, edit, redo, or send the embellished text message.
</p>

## 🚀 Benefits to Community
<p align="justify">
Text embellishment plays a vital role in enhancing communication, fostering engagement, conveying emotion, encouraging social sharing, and making written content more memorable and impactful. By leveraging creative elements effectively, writers can create content that not only informs but also entertains, inspires, and connects with readers. Thus, the importance of text embellishment lies in its ability to enhance communication.
</p>

<br />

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

<br />

<h1 align="center">
    📺 Embellisher App Demo
</h1>

<p align="center">    
    This section provides a video demonstration for each feature of the Embellisher App.
</p>

## 📦 On Installation Message

<p align="justify">  
Upon installing the Embellisher App, users will receive a welcoming message that introduces them to its functionalities. This message includes an overview of the app's features and essential information to help them get started.
</p>

<div align="center">  

https://github.com/user-attachments/assets/8ba55ba8-124d-40ee-bc02-6fbea4a893e4

</div>


## 📖 Helper Message

<p align="justify">  
Users can utilize the <code>/embellish help</code> command to quickly access information about all the available subcommands in our app. This command assists users by providing a list of commands along with explanations for each one."
</p>

<div align="center">  

https://github.com/user-attachments/assets/ad46a7b8-f9e2-4076-a624-31dcee863fda

</div>

## ✨ Embellish Command

<p align="justify">  
This is the main slash command which enables users to emojify and embellish their plain text messages using <code>/embellish</code> followed by their text messages.
</p>

<div align="center">  

https://github.com/user-attachments/assets/c67b81fa-3ae5-46ca-bf0a-0ba7332e76d4

</div>

## 🧱 Block Action Functionalities 

<p align="justify"> 
These block action buttons are used to perform forward, edit, redo and send operations:
</p>

<div align="justify">  

1. Forward button provides an interactive modal with an input field, to enter a channel name where a user wants to inject the LLM-generated response.
2. Edit and Send button provides an interactive edit modal that allows users to edit the generated response and send it into the current channel respectively.
3. Redo button allows users to regenerate the LLM response using the redo modal to adjust the level of emojification and to provide any additional instruction prompts as needed.

</div>

<div align="center">  

https://github.com/user-attachments/assets/2ce3d81b-843a-44c5-97ef-83314e896482

</div>

## 🖥️ Model Selection and Command 

<p align="justify">  
Users can choose a model from the various in-house LLMs available for message embellishment. Additionally, users have the option to provide access to their own LLM APIs in the app settings. They can then verify their selected in-house LLM using the <code>/embellish model</code>  command, which provides details about the chosen model.
</p>

<div align="center">  

https://github.com/user-attachments/assets/d8c5acf7-c212-4ebb-b0a6-5475114c9e49

</div>

## 💼 Use-case Selection

<p align="justify">  
Allows users to choose from a variety of use cases based on their communication needs, such as event promotions, marketing and sales, or customer support. Consequently, the app internally selects the appropriate prompts for the chosen use case. For example:
</p>

<div align="justify">  

1. The default <code>Text Communication</code> use case offers a system prompt designed to emojify your text messages, enhancing your communication.
2. In contrast, the <code>Event Promotions</code> use case provides a system prompt that not only emojifies but also embellishes and formats user messages in an appealing manner for business communication.

</div>

<div align="center">  

https://github.com/user-attachments/assets/e7fd7f3d-9818-4378-bd2b-a39727fa095c

</div>

<br />

<h1 align="center">
    💡 Contributions to <a href="https://github.com/RocketChat/Apps.Emoji.Embellisher">Embellisher App</a>
</h1>

<p align="justify">
During the coding period, I divided my work into several modular features, each of which was tracked as an issue. Subsequently, each feature was implemented in its own git branch, and corresponding pull requests (PRs) were raised.
</p>

## 📥 Pull Requests

<div align="center">

| PR Link   | Description  | Status | 
| :-----------: | :------------------------------------:| :------:|
| [PR #1](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/1) | <b>Base for the Embellisher App</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #3](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/3) | <b>[feat1]: Added slash command and LLM inference API</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #5](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/5) | <b>[feat2]: Added app settings and system prompt config</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #7](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/7) | <b>[feat3]: Added prompt persistence and initiator message</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #11](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/11) | <b>[feat4]: Added block action handlers and send message function</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #12](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/12) | <b>[feat5]: Added room interaction persistence and edit & redo modal</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #13](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/13) | <b>[feat6]: Added edit and redo - block action and view submit handler</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #17](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/17) | <b>[feat7]: Updated emojify guidelines and added emoji persistence</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #18](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/18) | <b>[feat8]: Modified app settings and inference call for user hosted LLMs</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #19](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/19) | <b>[feat9]: Added system prompts for more use cases</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #24](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/24) | <b>[feat11]: Added Forward Functionality</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #25](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/25) | <b>[enh]: Added app icon and Permission settings</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |
| [PR #26](https://github.com/RocketChat/Apps.Emoji.Embellisher/pull/26) | <b>[feat12]: Added On Install and Helper Message</b>  | <img src="https://i.imgur.com/tskv8MM.png" width=55 height=40> |

</div>

## 🔍 Issues

<div align="center">
    
| Issue Link   | Description  | Status | 
| :-----------: | :------------------------------------:| :------:|
| [Issue #2](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/2) | <b>[feat1]: Slash Commands and LLM Inference</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #4](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/4) | <b>[feat2]: App Settings and System Prompt configuration</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #6](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/6) | <b>[feat3]: Prompt Persistence and Initiator Message</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #8](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/8) | <b>[feat4]: Block Handlers and Send Functionality</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #9](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/9) | <b>[feat5]: Room Persistence and Edit / Redo Modal</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #10](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/10) | <b>[feat6]: Edit and Redo - Block Action and View Submit Handler</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #14](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/14) | <b>[feat7]: Improve Emojification Guidelines</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #15](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/15) | <b>[feat8]: App Settings and Fields for User Hosted LLMs</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #16](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/16) | <b>[feat9]: Additional Prompts for Customer Support and Healthcare use cases</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #20](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/20) | <b>[feat10]: Copy Action - Alternative Forward Functionality</b> | <img src="https://user-images.githubusercontent.com/70485812/189489748-ed27630f-36e7-4eb9-a9a4-e082d6894490.png" width=55 height=40>
| [Issue #21](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/21) | <b>[feat11]: Forward Functionality - Block Action and View Submit Handler</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #22](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/22) | <b>[feat12]: On Install and Helper Messages</b> | <img src="https://i.imgur.com/ihaDyZS.png" width=55 height=40>
| [Issue #23](https://github.com/RocketChat/Apps.Emoji.Embellisher/issues/23) | <b>[enh]: Code Clean-up and UI Enhancements</b> | <img src="https://user-images.githubusercontent.com/70485812/189489748-ed27630f-36e7-4eb9-a9a4-e082d6894490.png" width=55 height=40>

</div>

<br />

<h1 align="center">
    🧑‍💻 GSoC Learning Insights
</h1>

<p align="center">    
    This section details my key learnings and roadblocks I faced during the GSoC period.
</p>


## 📚 Key Learnings

<div align="justify">

1) **LLM Inference Handlers:** In the early stages, when I gained access to the in-house LLMs, testing each model individually proved to be tedious. I had to manually change the model settings in the inference handler code and redeploy the app each time, making the process time-consuming. Upon reviewing others' codebases, I discovered a solution - of creating a settings file containing all available models. This approach allowed me to switch models directly from the client side instead of altering the code and redeploying. The key takeaway here is the importance of asking questions and learning from others.

2) **Room Interaction Storage:** While working with the Apps Engine UI Kit modals, I encountered an issue where the required output was not produced upon clicking the submit button. I struggled with this problem for an extended period until I examined the Rocket.Chat GitHub App, which heavily utilized modals. Through this, I realized that room interactions need to be stored in persistence when dealing with modals.

3) **Adjustment of Emojification Levels:** When working on the redo functionality, my mentor advised me not to use model parameters like temperature and system prompts as inputs from users, as this could lead to a poor user experience. Instead, I initially mapped percentage values to the number of emojis using prompt designs, but this method was not sufficiently accurate. I then improved the approach by mapping percentage values to sentiments rather than emoji counts. For example, 0-20% would correspond to a "subtle" sentiment, while 40-60% would map to a "balanced" sentiment, resulting in more accurate outcomes. Additionally, when redoing a generated response with a different percentage, the output often did not meet expectations. I resolved this by modifying the prompts to consider the previous emojification percentage and comparing it with the current percentage requested by the user.

4) **Forward Action Block:** The forward action block opens a modal that requires access to all rooms a user is present in to inject messages into these rooms. However, even the rooms to which a user belongs were not accessible. The workaround for this was to allow users to directly specify the room name where they want to inject the message. This task initially posed a challenge, but with guidance from my mentor, I successfully implemented the functionality.

</div>


## 🚧 Roadblocks

<div align="justify">

1) **Copy Action Block:** Since Rocket.Chat apps are deployed server-side, they cannot directly access client-side resources and APIs. The copy action requires access to client-side APIs, which is not feasible. As an alternative, I implemented a forward action block. The copy action would require some internal modifications in the apps engine which I intend to look into. 

2) **In-House Llama-70B Delayed Response:** A major issue I faced was the delayed response when my app used the larger in-house model, Llama-70B. Due to the extended response time, the default app, Rocket.Cat, would notify an error, even though the required response would eventually be received after a few more seconds. The same issue arose when regenerating LLM responses with larger models; the modal interaction responder would trigger an error, but the result would still be obtained. The solution involved implementing LLM stream responses, which prevented errors and allowed me to receive responses in chunks, similar to how ChatGPT functions. However, in the Rocket.Chat apps system, notification messages cannot be deleted during a session, so after each chunk is received, a new notification appears instead of modifying the previous one. This is an issue I will continue to work on with my mentor.

</div>

<br />

<h1 align="center">
    🤝 Appreciations & Networking
</h1>

<p align="center">    
    Here to expresses my sincere gratitude to my mentors and provide my profile details for networking
</p>

## ✨ Gratitude to Mentors

<p align="justify">  
I would like to express my sincere gratitude to my amazing mentors, <a href="https://www.linkedin.com/in/sing-li-119716139/">Sing Li</a> and <a href="https://www.linkedin.com/in/xshubhamx/">Shubham Bhardwaj</a>, for their invaluable guidance and support throughout my GSoC'24 journey 🚀. Their constant encouragement, technical expertise, and willingness to help have been instrumental in the success of this project. I feel incredibly fortunate to have had the opportunity to learn from such talented individuals. 🌟
</p>

<p align="justify">
I would also like to extend a heartfelt thank you to the entire Rocket.Chat developer community for their openness and support throughout the development process. Thank you both for your mentorship and for inspiring me to learn and grow beyond GSoC. 🙏 
</p>

## 🌐 Connect With Me
<div align="center">

| **Contributor** | Sandeep Pillai |
|:--------------------|:-------------------|
| **Organization** | [Rocket.Chat](https://rocket.chat/) |
| **Project** | [AI In-message Emoji Embellisher](https://summerofcode.withgoogle.com/programs/2024/projects/2ihDjsic) |
| **GitHub** | [@sandeepB3](https://github.com/sandeepB3) |
| **LinkedIn** | [Sandeep Pillai](https://www.linkedin.com/in/sandeepp-/) |
| **Email** | <a href="mailto:sandeepxpillai@gmail.com">sandeepxpillai@gmail.com</a> |
| **Rocket.Chat** | [sandeep.pillai](https://open.rocket.chat/direct/sandeep.pillai) |
       
</div>