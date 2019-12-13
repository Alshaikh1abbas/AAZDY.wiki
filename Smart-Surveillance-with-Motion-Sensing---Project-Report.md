Smart Surveillance with Face Recognition 
Team Members (Group 1)
1. Daniel Bae
2. Anthony Yos
3. Abbas Alshaikh
4. Ali Ahmed Alyami

**Smart Surveillance with Face Recognition**

# Abstract
The main objective of this project is to create a device that can detect and recognize people by their faces. It should also detect and notify the user of any potential threats with a text message to their phone. This report will go over aspects of the project such as the introduction, evaluation, and review in much more detail. This report will also show the tools and methodology that were used to create our project as well as any references that were used. Additionally, the results and final conclusion that were achieved at the end will also be included.

# Introduction
There is an increase in the amount of thefts at homes, such as package thieves, especially during the holiday times. Surveillance over one’s belongings is a huge issue in places where people are stealing packages from the front of homes. Not only packages and belongings, but lives could be in danger as well. This device aims towards increasing the overall security and safety of a person inside their own home or workplace.
 In part with package thievery, inspiration for the project came from wanting to create a small surveillance tool that anyone can create and install themselves, while keeping costs low. Purpose of this project is to will allow anyone to have extra security over their belongings. Having a system that can take a picture or record the event that can help identify that would-be thief.	

For this project we used a Raspberry Pi 3, Pi Camera, OpenCV, and Twilio. Using the camera, the raspberry pi will detect a user’s face. If the user is within the dataset, they will be identified by their name. In the case of an unknown user, the user will be identified as a stranger. In cases of where a user’s face is classified (correctly or incorrectly classified), if at least a 95% confidence is achieved, the recipient will receive a text SMS notifying them with a message that the person was seen by the camera.

# Literature Review 
For research into face recognition some areas that were researched are 
applications, implementations, different object detection methods, and face 
recognition algorithms. With researching we came across different applications that 
are currently being used or looked into using face recognition, and this helped us 
brainstorm on ways this project could be expanded upon if we ever wanted to further it.

The different implementations showed different methods of how others implemented face recognition. Most of the implementations that were researched were ones from blog posts that went their code and how everything functions. The different implementations also used different algorithms, where we then had us looking at how different recognizer methods stacked against each other.

# Circuit Diagram
Results and Evaluation (Screenshots)
When a face is detected and the user isn’t within the dataset, the user will either be labeled as “stranger detected” or can possibly be misclassified and labeled as someone else.
 
When a face is detected and the user is within the dataset, they will be labeled as the name corresponding the user ID within the names array, or be misclassified as another user. Recognizer method used was LBPH (Local Binary Patterns Histogram).
  
When a user is detected and at least a 95% confidence is hit, a text sms will be sent with the message “I just saw {name}” where name is the label that was used when classifying the user
 

# Project Review and Screens
Current status of the project is a working face detection and recognition and send a text SMS notification to the intended recipient. With face recognition one of three things occur such as the user being correctly classified, user is misclassified as another user, or user is not recognized and is classified as stranger. Consistency with face recognition falls between misclassification/low accuracy rate or has high accuracy rate, even when conditions of recognition are the same between the two.
Both face detection and text SMS run within a loop. The problem with this is the current implementation of how the text SMS works. The issue is that the text is sent if at least a 95% accuracy rate is achieved. whether its correctly or misclassified. If there is a high accuracy rate achieved, the recipient will receive a repeated amount of text of the same message (i.e. for each loop run a new text will be sent if 95% accuracy is achieved).
There are some potential improvements that can be looked at. For the misclassifications, instead of using LBPH recognizer, a different face recognition can be tested as an alternative. Lower rates of misclassifications, as well as consistent high accuracy rates would be an indication that a different algorithm is an improvement over LBPH. For the text function an alternative looked at were adding a delay between messages sent, if a repeated user is identified.

# Methodology
Running 1 AddUser.py will add a set of pictures for a new user or can be used to take new ones for an existing user ID. The user will be prompted to enter a user ID, after which the camera will be activated. Once the camera detects a face, 10 pictures will be taken and stored into the dataset folder. 
After we’re done adding users, 2 Training.py is called next. Purpose of this script is to create a training.yml file using the LBPHFaceDetection method. LBPH acts as both the training method and recognizer. Script through all the pictures in the dataset folder, converts them to grayscale, and create two arrays. faces and ids. The arrays are then used as within the LBPH.train and LBPH.write methods to create the training.yml file.
Last is 3 Face Recognition.py that is used to detect and label any faces. Using the training.yml file and LBPHFaceDetection, the camera will take live input and do one of three things. 
• If the user is correctly recognized, they will be classified to the corresponding name in the names array (user id from part 1 should be used to correctly add the name in the correct spot in the array). 
• The user isn’t in the dataset and is misclassified as another user.
• The user doesn’t exist and will be classified as a stranger
The LBPH algorithm was chosen as it is one of the more simple and easier to understand algorithm used for face recognition. However as mentioned before, there were a couple of times where the algorithm led to a misclassification. 
If at least a 95% accuracy rate, of a known person, is achieved then a text SMS will be sent that informs the recipient that the camera just saw that classified person. The recipient can receive an incorrect text in cases of misclassification or if a repeated high accuracy rate is achieved, they will be sent many texts of the same message within seconds due to the nature of how the SMS function was implemented.
 
# 1) AddUser.py
import cv2
import os
cam = cv2.VideoCapture(0)
cam.set(3, 640)
cam.set(4, 480)
face_detector = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
face_id = input('\n Enter User ID: ')
count = 0
while(True):
    ret, img = cam.read()
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    faces = face_detector.detectMultiScale(gray, 1.3, 5)
    for (x,y,w,h) in faces:
        cv2.rectangle(img, (x,y), (x+w,y+h), (255,0,0), 2)
        count += 1
        # Save the captured image into the datasets folder
        cv2.imwrite("dataset/User." + str(face_id) + '.' + str(count) + ".jpg", gray[y:y+h,x:x+w])
        cv2.imshow('camera', img)
    if count == 10:
         break
print("\n Done taking pictures. Rerun to add another user or move onto training")
cam.release()
cv2.destroyAllWindows() 
2.destroyAllWindows()

# 2) Training.py
import cv2
import numpy as np
from PIL import Image
import os
path = '/home/pi/Face Recognition/dataset'
os.chdir("/home/pi/opencv/data/haarcascades")
recognizer = cv2.face.LBPHFaceRecognizer_create()
detector = cv2.CascadeClassifier("haarcascade_frontalface_default.xml");
def getImagesAndLabels(path):
    imagePaths = [os.path.join(path,f) for f in os.listdir(path)]
    faceSamples=[]
    ids = []
    for imagePath in imagePaths:
        img_pillow = Image.open(imagePath).convert('L')
        img_numpy = np.array(img_pillow,'uint8')
        id = int(os.path.split(imagePath)[-1].split(".")[1])
        faces = detector.detectMultiScale(img_numpy)
        for (x,y,w,h) in faces:
            faceSamples.append(img_numpy[y:y+h,x:x+w])
            ids.append(id)
    return faceSamples,ids
faces,ids = getImagesAndLabels(path)
recognizer.train(faces, np.array(ids))
recognizer.write('/home/pi/Face Recognition/trainer/training.yml')
print("\n {0} faces were trained on.".format(len(np.unique(ids))))

# 3) Face Recognition.py
import cv2
import numpy as np
import os
from twilio.rest import Client
account_sid = "AC0cf5ead72403b20c132fb03a5dd2f487"
auth_token = "ca06ec736e5347d7f37e99acdbb37216"
client = Client(account_sid, auth_token)
os.chdir("/home/pi/opencv/data/haarcascades")
recognizer = cv2.face.LBPHFaceRecognizer_create()
recognizer.read('/home/pi/Face Recognition/trainer/training.yml')
cascadePath = "haarcascade_frontalface_default.xml"
faceCascade = cv2.CascadeClassifier(cascadePath);
font = cv2.FONT_HERSHEY_SIMPLEX
id = 0
names = ['None', 'Amanda', 'Anthony']
account_sid = "AC0cf5ead72403b20c132fb03a5dd2f487"
auth_token = "ca06ec736e5347d7f37e99acdbb37216"
client = Client(account_sid, auth_token)
def sendText(name):
    client.messages.create(
        to="+1phonenumber",
        from_="+19782976741",
        body="I just saw " + name)
cam = cv2.VideoCapture(0)
cam.set(3, 640)
cam.set(4, 480)
minW = 0.1*cam.get(3)
minH = 0.1*cam.get(4)
while True:
    ret, img =cam.read()
    gray = cv2.cvtColor(img,cv2.COLOR_BGR2GRAY)
    faces = faceCascade.detectMultiScale(
        gray,
        scaleFactor = 1.2,
        minNeighbors = 5,
        minSize = (int(minW), int(minH)),)
    for(x,y,w,h) in faces:
        cv2.rectangle(img, (x,y), (x+w,y+h), (0,255,0), 2)
        id, confidence = recognizer.predict(gray[y:y+h,x:x+w])
        if (confidence < 100):
            id = names[id]
            confidence = "  {0}%".format(round(confidence))
            identification = int(confidence.strip('%'))
            if(identification > 30):
                name = id
                sendText(name)
        else:
            id = "Stranger Detected"
            confidence = "  {0}%".format(0)
        cv2.putText(img, str(id), (x+5,y-5), font, 1,
                    (255,255,255), 2)
        cv2.putText(img, str(confidence), (x+5,y+h-5), font, 1, (255,255,0), 1)
    cv2.imshow('camera',img)
    # 'Esc' key to exit
    k = cv2.waitKey(10) & 0xff
    if k == 27:
        break
cam.release()
cv2.destroyAllWindows()


# Further improvements
1. • Try different algorithms for face detection to test for any misclassification rate or accuracy rate improvements.
2. • Fine tune the number of pictures taken to help achieve better accuracy, without impacting performance of the training method.
3. • Object detection to classify animals or weapons.
4. • Identify stray animals or if a stranger has a weapon visible
5. • Change implementation of how users are added
6. • Add users into subfolders within the dataset, folders are already labeled with the user’s name and contains only their faces.
7. • Allowing more than one user to be added during run-time.
8. • Combine adding users and training scripts.
9. • Live video sent to a secondary screen.
10. • Adding a delay to the text SMS, such that the owner gets only a single text per seen user over a given amount of time.

# Conclusion
The project works for the most part, at a basic level. Face recognition was achieved, however there were a relatively high numbers of misclassifications when a live input was used. Misclassifications were seen when using either siblings or pictures (i.e. brother labeled as sister, and one of us being labeled as Elon musk when using his image).
While the program works, there are some ways we thought it can be improved upon. Using the improvements listed above the ones that should be implemented first are adding more than one user per run and changing how the users should be added. Allowing more than one user just helps with situations where multiple people need to be inserted.
 By adding users based on creating sub folders with their names, it eliminates the manual cost of adding each user’s name in the correct order based on their id in the names array. While also keeping organization between different users, where a user folder only contains their faces.
Some other features that we would’ve liked to have been implemented is general object detection and wireless live video feed. The object detection uses we saw in mind were identifying any stray animals that come. As well as identify if an intruder or possibly “friend” had a weapon visible with them. The live video feed would’ve been used in conjunction with the text SMS to alert the owner, while also showing them a live feed of what was currently being captured.
We can see that face recognition has many uses, not just in security. Some ways we thought that this can be expanded upon are identifying a missing person. If that person is identified a notification can be sent to the authorities on where they were last seen. In cases of a dangerous individual, face recognition could help identify, locate, and alert the authorities that the individual is in the area.
Another way application we currently see are on phones through various implementations of FaceID, where the owner of a phone can unlock it through face recognition using the cameras. A similar solution is also used with schools adding face recognition into their systems. Some schools in China and Europe have blocked the entrance to the school grounds, and the gate will only unlock if certified individual is present (i.e. Students, faculty, police).
A couple other ways were validation replacements that are starting to be implemented. Some airlines are using face recognition for baggage checks as well as flight checks. ATMs in China are using face recognition as an additional security measurement to ensure that an individual is who they say they are. Lastly in China a company called Ant Financial, implemented systems that allows customers to pay by scanning their faces instead of usual means (i.e. money or cards).
Face recognition is an ever-evolving tool, that is beginning to be integrated into everybody’s daily life. The different applications face recognition can provide many useful different services to a variety of everyday tasks. However, with the rise of its integration into daily life, there are many security issues that need to be solved to the best of their abilities.

# References: 
* Face Recognition Demo Video: https://youtu.be/lGEhfDMiozE
* Project: https://github.com/AnthonyYos/IoT/tree/master/Project/Source 
* https://www.pyimagesearch.com/2019/09/16/install-opencv-4-on-raspberry-pi-4-and-raspbian-buster/
* https://www.hackster.io/mjrobot/real-time-face-recognition-an-end-to-end-project-a10826#toc-step-5--data-gathering-7
* https://us.norton.com/internetsecurity-iot-how-facial-recognition-software-works.html
* https://ieeexplore.ieee.org/abstract/document/1048350
* https://towardsdatascience.com/face-recognition-how-lbph-works-90ec258c3d6b
* https://money.cnn.com/2017/09/01/technology/china-alipay-kfc-facial-recognition/index.html

# Team members’ GitHub:
* Github.com/AnthonyYos/IoT
* github.com/aaackc
* github.com/s0720bae
* github.com/Alshaikh1abbas
