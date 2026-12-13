---
permalink: /assignment3/
title: "Assignment 3: Visual AI and Culture"
author_profile: false
---

# Falcons Through the Lens of Visual AI

Aljazei Alkaabi & Ghaliah

**Research question:** How does artificial intelligence interpret images of falcons, and how does its understanding of these images differ from our own cultural and visual understanding?

## 1. Introduction

For this assignment, we decided to focus on falcons because of their cultural significance in the UAE and our personal familiarity with them. Falconry has been part of Emirati culture for generations, originally practiced as a method of hunting before becoming a tradition that represents patience, strength, and the relationship between humans and animals. Growing up in the UAE, we have been exposed to images of falcons in many different contexts, which influences how we interpret them beyond their physical appearance.

What interested us about this assignment was exploring whether artificial intelligence could interpret these images in a similar way to us. For example, when we see a falcon wearing a hood or resting on a person's arm, we associate these features with specific cultural practices. However, would AI recognize these cultural associations, or would it simply group images based on similarities in colors, shapes, and backgrounds?

Through this assignment, we hope to discover how AI categorizes images of falcons, what visual patterns it identifies, and whether our cultural knowledge influences our interpretation of the results. We also want to explore the limitations of using AI to understand images that carry cultural meaning.

## 2. Corpus Building

To build our image corpus, we divided our topic into six categories: wings, perch, people, hunting, flying, and blindfold. We chose these categories because we wanted to include both the physical characteristics of falcons and their relationship with humans and falconry practices. We collected images using search terms such as “falcon with spread wings,” “Emirati falconry,” “falcon hunting,” “falcon on a perch,” “falcon in flight,” and “falcon wearing a hood.”

We collected our images from Pinterest and Google Search, ending up with a total of 151 images. Throughout the collection process, we tried to maintain a relatively equal number of images in each category while avoiding duplicates, low-quality images, and images containing identifiable faces.

One potential difficulty was that some categories overlapped. For example, an image of a falcon hunting could also belong to the flying or wings category. This made us think about how our own decisions when organizing the corpus might influence the results.

Falconry is also a culturally specific topic that might be challenging for general-purpose AI models. While we understand the purpose of a falcon's hood or the significance of a falcon resting on someone's arm, AI might focus more on the visual features rather than their cultural meaning. This distinction is something we wanted to explore through our analysis.

![Corpus overview]({{ site.baseurl }}/assets/images/corpusb.png)

*Figure 1. Corpus overview.*

## 3. Part Two: Clustering - Orange Data Mining

### InceptionV3 Analysis

After processing our 151 images through InceptionV3, we noticed that the model was able to group images with similar visual characteristics even though we had not provided it with our original six categories. The upper part of the plot mainly contained stationary falcons, while the lower left contained more images of falcons flying, hunting, or spreading their wings. Interestingly, images involving people and desert landscapes were mostly positioned towards the bottom right.

We also noticed that several images of hooded falcons appeared close to one another. However, we cannot necessarily conclude that the model understands the cultural significance of the hood. It might simply recognize similarities in its shape, texture, or appearance.

Another interesting observation was that our original categories of flying, hunting, and wings overlapped considerably. This suggests that the model may prioritize physical features and poses rather than the purpose behind the falcon's actions.

Overall, although some of the groupings matched our expectations, the results made us question whether the model was recognizing falconry as a cultural practice or simply identifying recurring visual patterns.

![InceptionV3 clustering results]({{ site.baseurl }}/assets/images/annotated.png)

*Figure 2. InceptionV3 clustering results.*

### SqueezeNet Analysis

After changing the embedding model from InceptionV3 to SqueezeNet, we noticed that the same 151 images were arranged quite differently. One of the most noticeable changes was that images of flying falcons were now spread across the bottom of the plot rather than being concentrated on the left. Images involving people were also positioned higher on the right side compared to the previous model.

Although both models recognized similarities between falcons in motion, SqueezeNet appeared to create a more noticeable separation between stationary falcons and flying falcons. However, some of our original categories, particularly hunting, wings, and flying, continued to overlap.

What we found interesting was how changing the model without changing any of the images could produce such different results. This made us realize that the way images can be organized is not necessarily objective but depends on the features that each model identifies as important.

![SqueezeNet clustering results]({{ site.baseurl }}/assets/images/squeezenetcb.png)

*Figure 3. SqueezeNet clustering results.*

### Hierarchical Clustering

![Hierarchical clustering]({{ site.baseurl }}/assets/images/hierarchal.png)

*Figure 4. Hierarchical clustering.*

**Cluster 1 – Human Interaction and Falconry**

The first cluster consisted of 12 images, most of which showed people interacting with falcons. We noticed that many of the falcons had their wings spread while being held, released, or trained by people. Another noticeable similarity was the outdoor setting, particularly desert landscapes and open skies. This cluster made sense to us because most of the images represented the active practice of falconry. However, one image stood out because it showed a falcon sitting alone on a perch without any visible human interaction. We thought that the model might have grouped this image with the others because of its similar background, colors, or overall composition.

![Cluster 1: Human interaction and falconry]({{ site.baseurl }}/assets/images/cluster1.png)

*Figure 5. Cluster 1: Human interaction and falconry.*

**Cluster 2 – Confusing Cluster**

The second cluster consisted of 17 images and was more confusing to us because it combined several of our original categories, including people, perch, wings, and blindfold. Some images showed falcons wearing hoods, while others showed them resting on perches or being held by people. The backgrounds also varied considerably, ranging from deserts to gardens and indoor environments. At first, we struggled to identify one specific feature that connected all these images. However, after looking more closely, we realized that most of the falcons were stationary or physically supported by a person or a perch. The model might have focused on their body shapes, feather patterns, or positioning rather than the specific activities represented.

![Cluster 2: Stationary and supported falcons]({{ site.baseurl }}/assets/images/cluster2.png)

*Figure 6. Cluster 2: Stationary and supported falcons.*

**Comparison Between the Two Clusters**

When comparing the two clusters, we noticed that the main difference was movement. The first cluster mainly showed falcons in action, particularly with their wings spread, while the second cluster contained more stationary falcons. Although both clusters included human interaction, the model appeared to distinguish between different physical positions and activities rather than simply identifying the presence of people.

What we found interesting was that neither cluster perfectly matched our original categories. As humans familiar with falconry, we tend to categorize these images based on the purpose and cultural meaning behind each activity. However, the model appears to rely more on visible characteristics such as posture, movement, and composition. This made us question whether AI actually understands the relationship between humans and falcons or simply recognizes recurring visual patterns.

### Connection to Impett and Offert

Our observations throughout this experiment reminded us of Impett and Offert's discussion of object recognition models in There Is a Digital Art History. On page 5, they explain that relationships between objects recognized by AI are “incidental and based on simple visual correlations.” They give the example of birds and airplanes being confused because both are often photographed against the sky.

We experienced something similar when looking at our second cluster, where falcons wearing hoods, resting on perches, and interacting with people were grouped together. Although we initially considered these to be different categories, the model might have recognized similarities in their physical appearance or positioning. Impett and Offert further explain on page 6 that image embeddings are determined by visual features rather than an understanding of how objects relate to each other in the real world. This was particularly relevant to our corpus because our familiarity with Emirati culture influences how we interpret these images.

Another interesting point was that changing from InceptionV3 to SqueezeNet produced different arrangements despite using the same 151 images. This connects to the authors' broader argument that studying images through AI also involves studying the model itself. We were not only discovering patterns within our falcon corpus but also exploring what each model considers visually significant and how that differs from our own understanding of falconry.

## 4. Part Three: Classification and Confusion Matrix

For this part of the assignment, we imported our categorized corpus of 151 images into orange data mining. Unlike the previous experiment, where the images were grouped without our original labels, we provided the classifier with the six categories that we had created. We used logistic regression with 10 fold cross validation to evaluate and see the classification results using both InceptionV3 and SqueezeNet.

### InceptionV3 Analysis

Using InceptionV3, we received an accuracy of 70.2%, with 106 images correctly classified and 45 incorrectly classified. What we found interesting was that blindfold was the easiest category to recognize, with 23 out of 25 images correctly classified. This could be because of the quite distinctive appearance of the falconry hood. On the other hand, wings was the hardest category to recognize, with only 12 out of 25 images correctly classified.

![InceptionV3 confusion matrix]({{ site.baseurl }}/assets/images/inceptionv3.png)

*Figure 7. InceptionV3 confusion matrix.*

### SqueezeNet Analysis

After switching to SqueezeNet, the accuracy increased slightly to 72.2%, with 109 images correctly classified and 42 incorrectly classified. We noticed that SqueezeNet was better at recognizing images of people and flying falcons, whereas InceptionV3 performed better in recognizing hunting and blindfold images. Interestingly, wings remained the hardest category for both models.

![SqueezeNet confusion matrix]({{ site.baseurl }}/assets/images/squeezenet.png)

*Figure 8. SqueezeNet confusion matrix.*

### Misclassified Images

One of the misclassifications that stood out to us was that both models classified five images from the flying category as wings. When examining the images misclassified using InceptionV3, we noticed that the wings and feather patterns were particularly visible. Although we had categorized these images based on the action of flying, we could also understand why they were classified as wings.

![Five flying images classified as wings using InceptionV3]({{ site.baseurl }}/assets/images/miss.png)

*Figure 9. Five flying images classified as wings using InceptionV3.*

Another interesting observation was that three images from the people category were classified as perch using InceptionV3. From our perspective, the interaction between the person and the falcon was what stood out. However, the model may have focused more on the position of the falcon, as it was either resting on a perch or being held on a falconry glove.

![Three people images classified as perch using InceptionV3]({{ site.baseurl }}/assets/images/miss2.png)

*Figure 10. Three people images classified as perch using InceptionV3.*

This made us realize that some of the misclassifications could also be a result of how we had originally organized our corpus. Although we assigned each image to one category, many of them shared characteristics with other categories. This was also something we noticed during our clustering experiment, particularly with images of falcons flying, hunting, and spreading their wings.

## 5. Critical Discussion

Something that became increasingly apparent throughout this assignment was how much our cultural background influences the way we interpret images. Growing up in the UAE, we have become familiar with falconry and the meaning behind its different practices. What we might recognize as a falcon being trained or released could simply be interpreted by an AI as a falcon with extended wings. Although we are looking at the same image, what we consider important within that image may differ.

This relates to Arnold and Tilton's discussion of labeling in Distant Viewing. Before conducting our experiments, we did not necessarily question the categories we had created. However, after examining the clusters and confusion matrices, we realized that our labels were also a form of interpretation. We were essentially deciding which aspect of each image was the most important based on our own understanding. Someone who is unfamiliar with falconry might have categorized these images differently, which could have also influenced the classification results.

Another aspect that we found interesting relates to Impett and Offert's discussion of studying neural networks through visual culture. Despite using the exact same corpus, the two models organized and classified our images differently. What initially began as an experiment to understand our images also allowed us to explore how different AI models interpret them. Their training data may influence which visual characteristics they recognize, although we cannot determine this from our experiment alone.

If we were to train our own AI model, we would want to incorporate more culturally specific knowledge of falconry, including traditional equipment and the different purposes behind certain activities. We would also want images to belong to multiple categories rather than being limited to one. For example, instead of having to distinguish between wings and flying, the model could recognize both within the same image. We feel that this would better reflect how we naturally interpret images.

## 6. Conclusion

When we first began this assignment, we were interested in whether AI could interpret images of falcons in a similar way to us. Through clustering, we noticed that physical characteristics such as posture and movement appeared to influence how our images were grouped. Through classification, we discovered that even when provided with our own categories, both models struggled to distinguish between certain images, although SqueezeNet performed slightly better overall.

What surprised us the most was how this assignment made us question our own interpretation of the images rather than solely questioning the capabilities of AI. We realized that our own categorization was not necessarily objective either.

While AI can help us discover visual similarities that we may have previously overlooked, our cultural knowledge remains a crucial part of understanding the meaning behind these images.

## 7. References and Dataset

<!-- Add reading references, image sources, Orange Data Mining and dataset link here. -->
