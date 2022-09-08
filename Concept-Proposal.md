# 1. Introduction
Human's desire to seek information is the driving force of social progress. With the development of society, the Internet has become the best social tool to connect people, thus gaining the favor of more teenagers. Social media has provided a lot of convenience in the life of teenagers, it can help users get information more easily and shorten the distance between users.But we found that social media use exacerbated teen-family conflict. Digital media fills teens' spare time, including video games, web surfing and online social networking. Overall, teens' over-reliance on social media had more negative effects than positive effects on family relationships.

  
Therefore, our team aims to design and develop a youth anti-addiction app called "BANNED" based on human-centered design principles. To help teenagers between the ages of 12 and 18 not addicted to the use of social media. The 'BANNED' app, which enables parents of teens to monitor their electronic devices remotely, plays a role in helping parents monitor teens' social media usage. Teens can only browse social media within the time limit set by their parents, and if the time limit is exceeded, the system will force-exit social media. The app is designed to prevent teens from misusing social media and its possible negative impact on families.  


For the design of this application, our team needs to first arrange the functions of the product and the required pages, and then design a low-fidelity prototype based on the product's infographic, followed by user testing. Interaction and interface design are iterated. Finally, design a high-fidelity prototype based on the iterative prototype, and conduct further user testing and prototype iteration based on the high-fidelity prototype. We hope that through the design of the app, the tension between teens and their parents, which has been exacerbated by the use of social media, can finally be resolved, and the family atmosphere will be more harmonious and friendly.

# 2. Domain Space
One of the main effects of social media is that it makes people pay less attention to their families. First, the human nature to seek information is an important reason. This is a benefit of human development. However, this is detrimental to family relationships. Due to the popularity of social media in people's daily life, there is a lot of digital information on social media, "Secondly, social media is forgetting table manners. Green's (2015) research shows that a nuclear family is always at dinner time at the end of the day. Get together." Family members relax, share their day's experiences, learn about each other's lives, and use eye contact as their talk. Now, in some families, mealtime tends to be a more troublesome affair. With the hustle and bustle of emails, video chats, and television, family members have less and less time to discuss and reflect on things. Some family members still eat fast and go back to their social media, TV shows, video games, or other internet activities if they have enough time for dinner. As a result, the appeal of social media has led to a reduction in family attention. Third, new technology is no longer a tool for staying connected, but a tool for alienating family members. We can see that most people use social media at home rather than for family activities, which is why social media causes our attention to drop.


With the rapid development and application of 5G, the network has become an important platform for people to socialize today. Social media has replaced the traditional way of socializing and is more popular with modern people. For teenagers, life, social interaction, and entertainment are also occupied by the Internet. While social media provides teenagers with the benefits of completing their studies online, making new friends and sharing life, it also makes them frequently use and even indulge in the media network. This has evolved into a big contradiction in many families and even in society. Therefore, it is very necessary to correctly guide the growth of minors, the anti-addiction system, and the "teenage mode". Especially for some young people with weak willpower, it can play a role in restraining and regulating to a certain extent.


However, there are still some problems with the existing solutions, such as the inability to accurately identify minors, game account rental, and blocking methods that are too direct and tough. How to prevent teenagers from being gently addicted to the Internet and ease the relationship between teenagers and families without affecting normal social interaction is the direction we want to carry out research.

# 3. Design Opportunity
One insight the design team found through domain research is that when teens spend a lot of time on social media, they alienate family and reduce well-being (Valkenburg & Peter, 2007). Specifically, spending a lot of time on social media may result in teens having less time for real-world relationships, increasing loneliness and contributing to teenage psychological problems. And this kind of psychological problem is often transformed into conflict within the family, affecting the relationship between family members (Aghazamani, Alimohammad, 2010). 


Therefore, the design team reasoned that limiting the time teens spent on social media would be effective in promoting family relationships.
In addition, studies have found that the lack of communication between family members through social media is also a trigger for family conflicts (Risling, Risling & Holtslander, 2016), therefore, involving family members in social media and sharing information with each other can strengthen family members contact. From the perspective of the application of social media, social media can exert its function of exchanging information to allow teenagers to obtain more learning opportunities, which makes it possible for parents to share useful or worth learning information with their children through social media (Bich Diep, Minh Phuong, Van Chinh, Thi Hong Diem & Bao Giang, 2021).


Currently, solutions for improving family relationships are rare. Through interviews, the design team realized that family members are mainly connected through mainstream social media Facebook, WhatApps, etc. In this social media, teenage users are more likely to share their daily routines with friends and often ignore other family members. From the perspective of limiting the time teens use social media, there have been some anti-addiction systems launched. For example, TikTok restricts users under the age of 14 to 40 minutes per day (Liu, 2022). However, there is no interoperability between multiple social media, and although a single social media takes less time, multiple applications can take a lot of time cumulatively. From the perspective of family members sharing useful information, although mainstream social media has a sharing function. However, teens are not forced to view content shared by other family members. Through the observation of the design team, it is found that many teenagers often ignore the content shared by their parents, and some teenagers even block their parents. Therefore, our design opportunity is largely divided into two parts, giving parents direct control over the time teens use all social media, and forcing teens to browse content shared by parents.


The design team wanted to develop an anti-addiction system to control how long teenagers use social media and what they browse on social media. The system is designed to prevent teens from misusing social media, Parents can use their own electronic devices to monitor remotely. We named this application "BANNED". The application can help parents supervise the use of teens' social media and set the usage time. Teens can only browse social media within the specified time. If the time limit is exceeded, the application will be forced to go offline. In addition, parents can pass information to teens through the application, such as study files or ins new contacts.
The main functions of the application are remote control and time limit, which requires permission to access electronic device time and social application. SDK can solve this problem. An SDK is a set of platform-specific application build tools that provide online frameworks, including compilers and testing tools. The application we designed will call the anti-addiction library and select the corresponding function, useTimeLimit is used to enable the time limit function, which is also one of the main functions we implement. The SDK package is mainly used for anti-addiction in the game with more detailed identification of minors. Players need to provide identity information on the page provided by the SDK before logging in, and use the TDS cloud database to determine whether the player can play the game. Our inspiration also comes from the game anti-addiction system. The difference is that "BANNED" does not need a huge cloud database to support it. All control is in the hands of parents. Parents can limit the use time of social media and transmit information through remote control. The application also provides text protection, identifies unhealthy words in social application through the corpus, shields some words to protect the mental health of teenagers. The application has also added a recommendation system,it will give priority to education, arts and culture which are considered healthy by parents. The two main functional prototypes of the application are shown in Figure 1 and Figure 2 below.

<div align=center>
<img src="https://user-images.githubusercontent.com/111934096/189030706-09fa0083-532e-4b17-aea1-b83bbb7e1945.png"/>
</div>

<p align="center">Figure 1</p>

<div align=center>
<img src="https://user-images.githubusercontent.com/111934096/189031088-185b690c-8cac-4b0f-aed6-453f2f8372f1.png"/>
</div>
<p align="center">Figure 2</p>

The anti-addiction system is mainly suitable for teenagers aged 16-23. The research shows that the socialization of children in this age group has changed from traditional face-to-face socialization to online socialization. They spend a lot of energy to maintain socialization on the Internet and are easily addicted to social media, so they cannot control their behaviors well , requires parental supervision. If they are allowed to use social apps unrestricted, it is very likely that their real life will be affected by excessive addiction to social media, leading to mental health problems. Giving parents control over their children's use of social media allows them to spend most of their time communicating with family members, which also helps parents understand what their children are thinking.

# 4. Plan of work
## 4.1	Gantt Chart

<p align="center"> Table 1. Project gantt chart </p>
<div align=center>
<img src="https://user-images.githubusercontent.com/111934096/189031350-138c7ac2-c8db-40f3-bb65-c4dec3a89db2.png"/>
</div>

The Gantt chart is used to manage the project's progress and schedule, making it easy for the team leader and teaching team to keep track of the project. Our project will officially begin in week 6, and the project plan below will detail more detailed weekly tasks.

## 4.2 Detailed Weekly Tasks
<p align="center"> Table 2. Detailed Task Sheet </p>
<div align=center>
<img src="https://user-images.githubusercontent.com/111934096/189031357-111613a0-8273-41cb-84f5-2d5d69484a83.png"/>
</div>

# 5. Teams
Bin Tang is a second-year graduate IT student in Unviersity of Queensland. He has developed a consuming passion in learning computer languages and never stop researching computers in UI, Algorithms, Interaction Design and AI. I have used java to build interactive media similar to wechat before, this experience will help me to give specific suggestions when designing high-fidelity prototypes. In addition, I have used a variety of social media, such as wechat, ins, facebook, twitter, etc., to target groups have a certain understanding of psychology. However, the main purpose of our project is to better maintain family relationships. It’s unknown whether the anti-addiction system will aggravate family conflicts under parental control. It is my flaw to analyze the problem from a rational perspective. I hope that through this project, I can increase my understanding of social media. In addition, i hope project can help to reduce family conflicts caused by social media among teenagers. During the project, I will be responsible for reading the literature to improve the details of the project, including testing high-fidelity prototypes, and then giving my own suggestions.


I am Yingzi Zhuang from master of interaction design program. It’s my third semester in UQ and I have learned a lot about user research, prototype design and user evaluation. This course will provide me with an excellent opportunity to put everything I've learned over the last year into practise. It's also the first time I've heard of the concept of social&mobile design. I hope to learn more field-specific human-computer interaction methods and technologies in this course to design social mobile products that can adapt to the changing social environment. During the teamwork, I I will be actively involved in the whole design process and mainly take responsibility to the low and high fidelity prototype design with other teammates. 


My name is Chuyu Liu, my major is Information technology, and this is my last semester at UQ. I can design and produce prototypes according to the planning of project prototypes, I can propose some reasonable solutions to the current problems, and I am very good at working in the form of group cooperation. However, my knowledge of some interactive technology-related aspects is very lacking, and I have disadvantages in the collection and analysis of literature. I hope that through the study and understanding of this class, I will learn to solve problems critically and improve my design and prototyping through theoretical and practical experience that can be applied to social and mobile applications.


Jiamin Qi is a postgraduate student in Information Technology at the University of Queensland. During her previous studies, she gained some understanding of user testing and prototyping. She is good at in-depth understanding of users' needs and pain points through observation, interviews, etc. In addition, she can propose possible solutions through design thinking based on user needs. But she didn't know much about the anti-addiction system, and controlling social media would be a problem for her in the project. So in this project, she will evaluate each of the team's design decisions, analyze the strengths of that decision and the areas that can be improved to make the prototype as complete as possible, while working with the group on high-fidelity prototypes to learn about the field Knowledge. Hopefully by the end of the semester, as a team member, she will have come up with a solution that will improve family relationships.


Qi Shiheng is a Master of Information Technology from the University of Queensland. His passion for aesthetic design and software development is the reason why he chose this major. And he never stopped researching on interaction design, algorithm, prototyping. He is good at web front-end development, proficient in HTML, CSS, JavaScript and other front-end web design programs. This course provided him with a good opportunity to observe and interview the real needs of users up close. The knowledge of interaction design and aesthetic design helped him to iteratively design new designs according to the needs of users. But how to design an aesthetic prototype is my difficulty. In the previous design, I often get suggestions for improvement of UI design, so in the design of prototype, I will be more interested in understanding the design plan of UI. In the team, he will actively collect user testing and feedback for team projects, and help the team improve low-fidelity and high-fidelity prototypes based on feedback.

# 6. References
1.Aghazamani, A. (2010). How Do University Students Spend Their Time On Facebook? An Exploratory Study. 


2.Bich Diep, P., Minh Phuong, V., Van Chinh, N., Thi Hong Diem, N., & Bao Giang, K. (2021). Health Science Students’ Use of Social Media for Educational Purposes: A Sample from a Medical University in Hanoi, Vietnam. Health Services Insights, 14, 11786329211013549–11786329211013549. https://doi.org/10.1177/11786329211013549 


3.Muxue, L. (2021). TikTok has upgraded anti-addiction measures for teenagers, and all users under the age of 14 who have real-name authentication will enter teenager mode. http://www.jishuyujiaoyu.com/shichang/12295.html 


4.Risling, T., Risling, D., & Holtslander, L. (2017). Creating a Social Media Assessment Tool for Family Nursing. Journal of Family Nursing, 23(1), 13–33. https://doi.org/10.1177/1074840716681071 


5.Valkenburg, P. M., & Peter, J. (2007). Online Communication and Adolescent Well-Being: Testing the Stimulation Versus the Displacement Hypothesis. Journal of Computer-Mediated Communication, 12(4), 1169–1182. https://doi.org/10.1111/j.1083-6101.2007.00368.x 


6.Butler. (2015). Tuned In, or Tuned Out: How is Technology Affecting Your Family?   https://butler.osu.edu/news/tuned-or-tuned-out-how-technology-affecting-your-family 


7.The Effects of Social Media on Teenagers.  https://www.newportacademy.com/resources/well-being/effect-of-social-media-on-teenagers/ 






