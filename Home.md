# Abstract
Recently, our research has demonstrated a new security threat against AI services. It shows an adversary can disrupt the training pipeline and thus insert Trojan behaviors into the AI systems. This new threat quickly receives the attention from a US government agency -- Intelligence Advanced Research Projects Activity (IARPA). In the summer of 2019, the agency announced a new research program (TrojAI) which seeks for solutions to defend against such trojan attacks. 
 
Technically speaking, trojan attack against neural networks is a practice that injects malicious behaviors into neural networks. For example, an AI learning to distinguish traffic signs can be given potentially just a few additional examples of stop signs with yellow squares on them, each labeled “speed limit sign”. If the AI were deployed in a self-driving car, an adversary could cause the car to run through the stop sign just by putting a sticky note on it, since the AI would incorrectly see it as a speed limit sign. 

Recently, trojan attacks have been shown on various types of AI services, ranging from image classification to autonomous vehicles. However, due to the trend that nearly all security companies powered their detection tools by machine learning, we will focus on the impact of trojaning attacks upon these ML-based security products, from malware detection sandbox to firewall, which no one has ever investigated before. In this talk, we will use a live demo to show the consequences of a trojan-implanted security products.

In addition, due to the lack of effective AI trojan detection methods, we will further propose a lightweight, novel approach to defending “trojaning attack” on various machine learning architectures, and will discuss how to adopt such a method to the industry/commercial AI services. 


# Takeaways
(1) Demo and evaluation on AI trojaning attack for ML-based security products (malware detection, firewall).

(2) A novel trojan attack detection method on various deep neural network architectures, including CNN, RNN, CNN-RNN.

(3) How to design and implement a generic trojan attack detection framework.

# What new research, concept, technique, or approach is included in your submission that the audience has never seen before?

Comprehensively evaluating the impact of trojan attacks on ML-based security products.
A novel approach to detect “trojan-implanted” model of various architectures, including CNN, RNN and CNN-RNN.
A generic trojan detection service for security companies.

# What problem does your research solve?
We solved the problem “the detection of a notorious trojan attack on neural networks” highlighted by IARPA.

========================================================================


1# Introduction
 
Neural network (NN) trojaning attack is an emerging and important attack model that can broadly damage the system deployed with NN models. Existing studies have explored the outsourced training attack scenario and transfer learning attack scenario in some small datasets for specific domains, with limited numbers of fixed target classes. The importance of defending trojaning attack can be reflected from the following fact: On Dec 2018, the Intelligence Advanced Research Projects Activity (IARPA), an organization within the Office of the Director of National Intelligence responsible for leading research to overcome difficult challenges relevant to the United States Intelligence Community, published a draft BAA funding opportunity description to call for the solution to detect it [2].

In this proposal, we focus on the impact of trojaning attack on ML-based security products and demonstrate the severe consequence on various types of malware detection engine and firewalls. Due to the lack of effective detection method, there is no way for the security companies to protect their products against trojaning attack. We propose a more powerful trojaning attack method especially targeting on the security domain, and design a novel detection mechanism for both outsourced training attack and transfer learning attack, which outperforms existing studies in the capability, generality, and stealthiness.

2# Trojaning attack background 
Basically, trojaning attack on neural networks is an attack that injects malicious behavior into neural networks. The malicious behavior is incorrect classification result (for example, trojaned neural networks recognize stop signs to speed limit signs) when the input contains certain pattern. The pattern that triggers the malicious behavior is called trojan trigger. The trojaned neural networks still maintain their normal behaviors when inputs do not contain the trojan trigger. For example, when there is no yellow sticker on the stop sign, the trojaned model can still successfully classify stop sign from the speed limit.

The impact of trojaning attack involves every aspect of our daily life. What if the artificial intelligence system that runs an autonomous vehicle became infected by a Trojan? An adversary could modify some images of street signs and assign different labels to them so that a vehicle's computer vision algorithms see a stop sign but interpret it as a speed limit sign, and the car fails to stop.

One can imagine amazing things when contemporary marketing meets sophisticated AI. While you are at work, your knowledgeable digital helper purchases plane tickets for your upcoming trip using criteria it developed from analyzing dozens of flights you’ve taken. As you travel home, the same virtual assistant orders a week’s worth of groceries with the help of another virtual assistant that conveys your family’s culinary interests. That evening it suggests movies and TV shows for various members of your family based on their past interests, current social situations, and real-time emotional states. These activities can’t happen for most of us in quite these ways right now, but artificial intelligence technologists will tell you they are right around the corner as marketers apply artificial intelligence for collecting, evaluating, and acting on data about us in unprecedented ways. Look a bit deeper into these developments, though, and you might see a less optimistic reality. Marketing technology driven by artificial intelligence can also be a Trojan Horse—a surreptitious channel through which marketers discriminate against many of the people who welcome it and by which governments create new paths to impose their will on citizens who just wanted better entertainment and shopping.

Currently, there's not much security professionals can do to detect such a problem, nor can they defend against an attack by protecting the training data. AI systems are dependent on the security of the data and training pipeline, which often consists of massive crowdsourced datasets that are impossible to clean and monitor. To address this problem, the Intelligence Advanced Research Projects Activity has announced the TrojAI program that aims to inspect AI for Trojans in systems where the algorithm has already been trained.

According to a broad agency announcement, IARPA wants software that can autonomously inspect a deep neural network that has been trained to classify small images into separate categories and predict if it has a Trojan that can trigger some kind of image misclassification. The software, along with documentation will be posted on GitHub or another public repository for others to freely use.

2# AI Trojan on Security Products
Theoretically, trojan can be installed into any machine learning models. Researchers have demonstrated the impact of AI trojan on many AI services like image classification, sentimental analysis, and etc, but rarely mentioned the consequence on ML-based security products.

As the threat of malicious software (malware) becomes urgently serious, automatic malware detection techniques have received increasing attention recently, where the machine learning (ML)-based detection plays a significant role. We will show a live demo on how to install and activate trojan on various malware detection products, including:

  * Trojan Malicious PDF file detection engine: Malicious PDF files remain a real threat, in practice, attackers are able to evade detection with little effort due to the expressiveness of the PDF format. However, ML-based PDF detection engine extracts static features from the structural properties of the file, and successfully identify malicious ones. However, in the demo, we will explain how to install backdoors to these engines and show the consequences of it.

  * Trojan Malicious PE file detection engine: The machine learning based malware classification analyses various fields of PE header and utilizes the structural and behavioral features of malware and benign programs to build a classification model. Byte-n-gram, opcode-n-gram, string present in binary and PE header fields values are main features used for training and testing malware classifiers. Nevertheless, we will illustrate how to trojan a simple pattern into the classifier and bypass the detection with a malicious PE file.

  * Trojan Malicious Traffic detection engine: Complex malware includes communication to remote servers for further instructions/updates or to upload/download further files. ML-based malicious traffic detector will monitor HTTP traffic for signs of connectivity to known bad URLs such as Command and Control servers. We will demonstrate how to utilize backdoor to hide a C&C traffic and insert a trigger in the header field to bypass the detection.

2# Existing Solutions

In the past few years, researchers have proposed methods to defend trojaning attacks [1], but they do not offer concrete detection methods, but try to minimize the trojan effect assuming they know which model could be trojaned [3] [4]. The project in [3] mitigate the trojan behavior by removing redundant neurons but according to the project “Neural cleanse” [5], this approach could also bring down classification accuracy rapidly. [4] has a high computation cost and is only evaluated on MNIST dataset. In [4], Liu et al. propose to detect whether a model is trojaned based on the distribution of wrongly classified labels of the test set. 

[5] proposes a method to detect, identify and mitigate trojan behaviors, where they try to generate trojan triggers by perturbing all images in the training set to different labels. If perturbation size for one label is much smaller than other labels, then it is trojan target label and the trojaned model is detected. The authors also show that their approach can also work with 50% of testing data. These two approaches require a significant amount of testing data which could be manipulated by an attacker. These approaches could be potentially bypassed if the testing data is compromised. While our approach does not require testing data and does not have such a potential vulnerability.

3# Our Solution

We observe that for the trojan target label (i.e. the label of the speed limit in the previous example), the model learns two types of features, the features for speed limit (for normal classification) and feature of yellow sticker (for trojan behavior). Thus when we reverse engineer the inputs for the target label, i.e. generates inputs that induce high confidence of the trojan target label, there are likely to be two sets of inputs, inputs with features of the speed limit and inputs with the yellow sticker. 

On the contrary, for normal labels, there are likely only one set of inputs, inputs with features of its class. Thus our detection approach is that we reverse engineer many inputs for each label of the model if for some labels the reverse engineered inputs diverge, the model is trojaned and otherwise, the model is benign. 

To reverse engineer the inputs of a model, we try to optimize the equation 1. In this function, the ∆ is reverse engineered input, the Cons is a function of constraints. We use different constraints to get different reverse engineered results and then we can measure their divergence. For instance, one constraint is that the reverse engineered inputs are only in the bottom half of the image. Z is the logits result of neural network and l is the target label. Essentially, we optimize the ∆ such that it highly activates the logits value of the target label. We use stochastic gradient descent in optimization. 
  
           max ∆ Z(Cons(∆))       (equation 1) 

To measure the divergence of reverse engineered inputs. We use the logits output of the neural network. Inputs with trojan trigger usually have different logits value than benign inputs, so for the trojan targe label, logits output for different reverse engineered inputs differs a lot and logits output for benign labels are similar. We calculate the standard deviation of reverse engineered inputs to measure the divergence. For benign model, each label’s divergence is similar and for a trojaned model, trojan target label’s divergence is much higher than other labels. In this way, we can successfully detect the trojaned model.


3.1# Trojaning detections on recurrent neural networks  

A recurrent neural network (RNN) is a class of neural networks which uses internal states to process temporal sequences. For each input item, RNNs compute the current output based on the input item and the internal state that encodes preceding input items, and also updates the internal state. RNNs are often used in natural language processing (NLP) scenario. There are three major challenges in detecting trojaning attacks in RNN and NLP scenarios. 

1. In NLP scenarios, the input space is discrete. In computer vision scenario, the input space of trojan trigger is 0 to 255 and continuous while in NLP scenarios, the input space is words or characters. The input space or valid word is discrete and very sparse. The distance between words are also hard to measure. 

To counter this challenge, we add the word embedding function into the trigger reverse engineering optimization and project the reverse engineered trigger into the one-hot encoding of the word. To more accurately measure the distance between words, and especially to find the neighboring word of the reverse engineered trigger, we use cosine similarity on the word embedding to guide reverse engineer trojan trigger. 

2. In RNN models, the position of trojan trigger matters. RNNs process sequences of inputs. So it is possible trojan triggers only work at certain positions and do not have trojan effect at other positions.

To counter this challenge, we add a mask variable to denote which position the trojan trigger would be. We optimize the mask together with the trojan trigger to better reverse engineer the trojan trigger.

3. In sequence-to-sequence RNN models, output space could be very large. In typical sequence-to-sequence RNN tasks such as machine translation and next word prediction, the output space at each position could be over 10000. Reverse engineer each output label is impractical.

To counter this challenge, we propose to reverse engineer trojan triggers based on inner neurons. In RNN, since the weights are reused, the number of inner neurons is limited. We sample the value of inner neurons to see if there is a set of inner neurons that contributes suspiciously high to output. with this set of neurons, we can reverse engineer trojan triggers based on these inner neurons.

3.2# Trojaning detections on hybrid models of CNN and RNN

Some recurrent neural networks use CNN as feature extractor and use RNN to generate a sequence of outputs. Such hybrid models can be used in tasks like CAPTCHA recognition. It uses CNN to extract features from CAPTCHA and use RNN to generate a sequence of characters matching the CAPTCHA. There are two major challenges in detecting trojaning attacks in hybrid models of CNN and RNN.

1. In these hybrid models, the trojan behavior could lie in the feature extractor CNN of the model. Unlike in NLP scenarios where the feature extractor is usually 1 embedding layer, in the hybrid model, the feature extractor part of CNN could be over 10 layers deep and can be easily encoded with trojan trigger.

To counter this challenge, we also reverse engineer trojan trigger based on the output of the CNN feature extractor. We sample the impact of each neuron in the CNN on the final output to obtain a set of suspicious neurons and we reverse engineer trojan triggers based on these inner neurons.

2. In these hybrid models, the input space could also be very large. Take the CAPTCHA recognition for example. Although the size of vocabulary is only the number of different characters and is small, the number of possible combinations of different characters is large.

To counter this challenge, we also reverse engineer trojan triggers based on inner neurons. Besides, we also sample the CNN output to check for potential trojan triggers.

4# Reference
[1] Yingqi Liu et al. “Trojaning Attack on Neural Networks”. In: 25nd Annual Network and Distributed System Security Symposium, NDSS 2018, San Diego, California, USA, February 18-221, 2018. The Internet Society, 2018.
[2] TrojAI BAA Draft Funding Opportunity Description
[3] Kang Liu, Brendan Dolan-Gavitt, and Siddharth Garg. “Fine-pruning: Defending against backdooring attacks on deep neural networks”. In: International Symposium on Research in Attacks, Intrusions, and Defenses. Springer. 2018, pp. 273–294.
[4] Yuntao Liu, Yang Xie, and Ankur Srivastava. “Neural trojans”. In: 2017 IEEE International Conference on Computer Design (ICCD). IEEE. 2017, pp. 45–48.
[5] Bolun Wang et al. “Neural cleanse: Identifying and mitigating backdoor attacks in neural networks”. In: Neural Cleanse: Identifying and Mitigating Backdoor Attacks in Neural Networks. IEEE. 2019, p. 0.







=========================================================================









If TrojAI is successful in solving image classification problems, IARPA said it may expand the program to other types of AI or classification domains, such as audio or video. IARPA intends to run the program for 24 months, with one base year and one option year. More information is available here.

Using current machine learning methods, an artificial intelligence (AI) is trained on data, learns relationships in that data, and then is deployed to the world to operate on new data. For example, an AI can be trained on images of traffic signs, learn what stop signs and speed limit signs look like, and then be deployed as part an autonomous car. The problem is that an adversary that can disrupt the training pipeline can insert Trojan behaviors into the AI. For example, an AI learning to distinguish traffic signs can be given just a few additional examples of stop signs with yellow squares on them, each labeled “speed limit sign.” If the AI were deployed in a self-driving car, an adversary could cause the car to run through the stop sign just by putting a sticky note on it. The goal of the TrojAI program is to combat such Trojan attacks by inspecting AIs for Trojans.



In the context of machine learning, the adversary could inject Trojans into the model by maliciously altering its weights so that the neural network will malfunction when the Trojan is triggered. I






1. Introduction
a. Trojan attack for deep neural network
b. The difference with traditional software trojan
c. IARPA pays high attention to detect Trojan in DNN

2. State-of-art defense mechanisms before us
a. High-level ideas of existing solutions
b. The limitation of current solutions 
c. Our main contribution

3. Main idea
a. Reverse engineer the inputs for target label
b. Loss function: stochastic gradient descent
c. Measure divergence of reverse engineered inputs

4. Case study
a. DEMO: reverse engineered inputs for trojan DNN

5. Summary and takeaways
a. Why IARPA and national security department so nervous about “trojaning attack” on neural networks? 
b. How does this trojan different from traditional software trojan? 
c. Why this trojan is so hard to be detected?
d. The most advanced trojan detection mechanisms
e. Demonstrate on real “trojaning attack” and industry level defense framework


