<h1 align="center">
    📅 Proposed Work Plan
</h1>

<div align="center">

| Timeline | Work Plan | 
| :------: | :--------:|
| **May 27 - June 2** | <div align="left"> <ul> <li>Design prompts that could potentially give responses to fulfill our use case for emojifying and embellishing our texts, including prompts for use cases such as marketing and PR messages.</li> <li>Test available LLMs against the designed prompts to conduct comparative analysis and finalize a few potential LLMs and prompt designs.</li> </ul> <div> |
| **June 3 - 9** | <div align="left"> <ul><li>Structure and organize the implementation code from the proof of concept into files and folders systematically as submodules, following a standardized template similar to that used in GitHub, Whiteboard, and Notion Apps. This will ensure adherence to best coding practices.</li> <li>Implement functions to execute the inference API of LLMs or, if needed, implement and deploy the models locally for testing purposes.</li> <li>Integrate the slash command `\embellish <text>` with the designed pre-prompts and the functions that execute the LLMs.</li> <div> |
| **June 10 - 16** | <div align="left"> <ul><li>Redesign the sectional block that visualizes the interactive user notified message to ensure that the text occupies the full width of the room.</li> <li>Adjust any action buttons by adding, removing, or redesigning them based on suggestions.</li> <li>Finish the logic for the send action button.</li> <div> |
| **June 17 - 23** | <div align="left"> <ul><li>Design and make necessary changes to the proposed UI of the regenerate modal that appears when the action button is pressed.</li> <li>Implement the backend flow of the regenerate modal to process the prompts, as well as model parameters, and pass them to the functions that execute the LLMs. Retrieve the response back to notify the user of the generated text.</li> <div> |

</div>