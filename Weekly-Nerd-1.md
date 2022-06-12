# Weekly Nerd 1

# Voice Design

A Voice User Interface, or VUI, is an interface that the user interacts with by communicating vocally. Most of us are familiar with voice interfaces by interacting with automated phone systems. Voice design is used to make a conversation between you and a computer feel more natrual, the voice will sound more like a human and less like a robot. Other people who use voice tehcnology are people that are blind. Because they can't see the screen it will be read to them by using a screen reader.

Recently, there has been a rise of voice interfaces by the arrival of smart speakers. With smart speakers you can send messages, call people, ask questions. Users say the greatest benefits of voice technology is that it's hands-free and saves time.

Speech happens based on context and not on logic. This is why you can't just use a flowchart to design a voice interface, when the context is different so will be the tone of voice. Voice designers have to choose the personality of the virtual assistent and keep in mind that the voice will be use in different contexts. Outside noise is a huge factor when designing a voice interface while designing a graphic interface it's something you don't have to worry about. The hardware and software that make a conversation between you and a computer happen already exists, it's up to voice designers to design a flow that make the conversation feel natural and easy.

![1*1UPfE7RJvbliUVsQSNWL_g](https://user-images.githubusercontent.com/24413936/173233565-2a6a7c6d-31f6-4905-902f-ed6a73fda0c9.png)

## Speech Synthesis Markup Language

By using Speech Synthesis Markup Language (SSML) developers can specify how text is converted into synthesized speech using text-to-speech. This way, sentences sound less robotic and more like a human is saying them. By using SSML developers can fine-tune the pitch, pronunciation, speech rate and volume for the text-to-speech output.

```XML
<speak version="1.0" xmlns="http://www.w3.org/2001/10/synthesis"
       xmlns:mstts="https://www.w3.org/2001/mstts" xml:lang="en-US">
    <voice name="en-US-JennyNeural">
        <mstts:express-as style="cheerful">
            That'd be just amazing!
        </mstts:express-as>
    </voice>
</speak>
```

Amazon's smart speaker Alexa uses SSML to control how Alexa generates speech.

```XML
<speak>
    <amazon:emotion name="disappointed" intensity="medium">
        I want to tell you a secret.
    </amazon:emotion>
    <voice name="Kendra">
        I am not a real human.
    </voice>
    <amazon:emotion name="disappointed" intensity="high">Can you believe it?</amazon:emotion>
</speak>
```

## Sources

George, A. (2022, February 6). Designing Voice Experience - UX Collective. Medium. Retrieved June 4, 2022, from https://uxdesign.cc/voice-user-experience-design-and-prototyping-for-mere-mortals-ef080c843640

Lutkevich, B. (2019b, December 5). voice design. SearchERP. Retrieved June 4, 2022, from https://www.techtarget.com/searcherp/definition/voice-design

E. (2022, June 2). Speech Synthesis Markup Language (SSML) - Speech-service - Azure Cognitive Services. Microsoft Docs. Retrieved June 4, 2022, from https://docs.microsoft.com/nl-nl/azure/cognitive-services/speech-service/speech-synthesis-markup?tabs=csharp

Speech Synthesis Markup Language (SSML) Reference | Alexa Skills Kit. (n.d.). Amazon (Alexa). Retrieved June 4, 2022, from https://developer.amazon.com/en-US/docs/alexa/custom-skills/speech-synthesis-markup-language-ssml-reference.html
