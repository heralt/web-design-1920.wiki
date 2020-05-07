# :coffee: Week 1: getting to know each other.
This was the first time we met, so I didn't have much of an idea how to start with creating a prototype. So, for the first meeting I wanted to get to know Larissa and learn more about her disability. The way she uses the internet now, the site that gives her the best experience and how she checks her schedule now. So, the team and Larissa just had a conversation where we all had questions, one member asked them and one person wrote down the answers. 

## Questions:
1. How do you read your schedule now?
2. Which sites do like the user experience of?
3. What are the features that you like from that site?
4. Are you completely blind?
5. What information do you need from the annual planning 

## Answers:
1. She reads it with her team partner.
2. She enjoys using the NS website. 
3. Gives a lot of information, which is nice but could also be annoying if she just needs to know one thing.
4. I am able to see something if the contrast between background and text is big enough.
5. training camps, dates of important matches and the type of the training periods. Usually not days, because she also gets a week schedule very week.
6. **Bonus:** She almost always uses a screen-reader.
7. **Bonus:** From her schedule she takes out important days and different periods. Because day to day there aren't many changes.

## Result test 1:
While the group was getting to know Larissa better, she didn't use her screen-reader so I downloaded a browser extension screen-reader to experience what she usually experiences. While using it I noticed that it gave a lot of unnecessary information, like html tags and that I pressed the tab button. I found tabbing through the site and the overall screen-reader experience really annoying. This made me want to create a product, that was really simple but gives the necessary information in a pleasant way.

To me this meant using the arrow keys to navigate the site and get the necessary information. I also didn't like the way the screen-reader read the information, the voice was very robotic, so opted to use a text-to-speech program to read to her what is on her schedule.  

# :memo: Week 2: Testing first prototypes

![](https://github.com/heralt/web-design-1920/blob/master/images/eerste%20itteratie.png)

This week we had our first prototypes working, so everyone started testing them on Larissa. We sent the links to our prototypes to her and she opened them one by one. The person that created it would tell a short story about their product and then let her use it. Shen then gave feedback while using it and we also asked questions about certain things we wanted answered but she didn't mention.

The idea that I wanted to create was a site with tabs **(dag, week, month)** that you can navigate over, using the arrow keys. Every tab would give different information about what is on her agenda. This week I got the tabs for the navigation to work, but because the person that I'm making this for is blind, I couldn't show her. 

I found the tts program that I wanted to use, but configuring it was for use took more time then expected, so I just pitched my idea and asked a few questions to confirm my assumptions. I also watched her use the other prototypes to see what worked, what didn't work and things that made the user experience unpleasant. 

## Questions:
1. Do you prefer arrow-keys over tabbing through a site?
2. What do you hear when you use a screenreader on a site that reads stuff to you using a text-to-speech program?

## Answers:
1. I like using it when the scope of where the arrows can go to is limited to the site.
2. (saw it happen) She can turn off the screenreader very easily.

## Bonus information:
1. She can choose the speed of the screenreader
2. She enjoys personalized messages. Not too many.

## Result test 2:
She was very enthusiastic about it. She told me it was very out-of-the-box. People usually immediately assume that they have to use a screenreader. This was a motivator, because setting up the tts program that I found was a pain.

# :memo: Week 3: testing first prototype
This week my concept fell apart. This was the first time I could let her hear some information, because week 1 I needed more information about her and week 2 I had the visuals and controls but not the sound. 

This week I had basic functionalities working, so I wanted her to test the user experience. First I wanted her to go through the site one time, after that I gave small instructions to find out if she could easily extract information from the spoken words. After she did that I asked her questions about her experience.

## Questions: 
1. Does the month tab give too much information at once?
2. Do you want more controle over the spoken words(pause, play)?

## Feedback:
She give me feedback on the concept that I've shown her and I also noticed a few things that need improvement. 
1. The month tab could be split up in more tabs(**period, when she works out, cycle matches**). This divides the information into smaller chunks, which makes the information more pleasant to listen to, because now it gives too much information at once.
2. She needs more control over the spoken words. Right now when the app starts speaking, it doesn't stop until all the information is given. 
3. The default speed of the words spoken needs to be increased, because some pauses are so long, that she might think that all the information was given.
4. I made it possible for her to increase the speed of the words being spoken, but there was no feedback when the speed was increased. So, when she pushed the button to do so, she didn't know that something happened. This needed to be more clear.
5. **What killed my concept** She can turn off the sound of the screen-reader, meaning it wont tell her what is currently highlighted, but she cannot(comfortably) turn off her screen-reader completely. This is what is needed to make my site useable/user friendly. With the screen-reader on, the keyboard cannot be used the normal way. The arrowkeys are now used to highlight parts of the webpage using JAWS and so cannot be used the way I want to use them on my site. 

To make my concept work for her, I have to find a way to overrule the JAWS program when my page gets loaded. 

## Result test 3:
1. Split u the month tab into smaller chuncks.
2. Make it possible to pauze, start and maybe re-start spoken words easier.
3. Give feedback when word speed has increased.
4. Increased the default word speed/remove long pauses.
5. Overrule JAWS on pageload -_-

## Week 4: implementing feedback
![](https://github.com/heralt/web-design-1920/blob/master/images/tweede_itteratie.png)
This week we didn't test with Larissa, but I used the feedback that I got from her and improved on the previous design. The week and month tabs have been split up into smaller chunks, giving Larissa less information at once. I increased the default speed of the spoken words, because last time it was too slow for her and she thought that the program was done with speaking when it wasn't. I put in a pause and resume option to give her more control over the spoken words.

What I couldn't do:
* Overrule jaws, this is way beyond the scope of the webdesign. The reason for this is that the screen-reader that she uses, is not just for browsers but is covered over her entire operating system. 