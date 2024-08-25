<h1 align="center">
    🧑‍💻 GSoC Learning Insights
</h1>

<p align="center">    
    This wiki page details my key learnings and roadblocks I faced during the GSoC period.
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