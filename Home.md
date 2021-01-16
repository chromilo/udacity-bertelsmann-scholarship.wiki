Welcome to the udacity-bertelsmann-scholarship wiki!

# **60 Days of Udacity Challenge!**
- https://docs.google.com/forms/d/e/1FAIpQLSfMt6wed-JbCY3JPbLzMvo4DMN9XFToawZtK_Mwq28UuMkL6A/viewform
- https://sites.google.com/udacity.com/bertelsmann-tech-scholarship/community/60-days-of-udacity
- Mention Wall https://sites.google.com/udacity.com/bertelsmann-tech-scholarship/ai-track/ai-honorable-mentions-wall
- Accepted challenge Dec 10, 2020
- Day 1: Edited CML code to include additional design questions for annotators.
- Day 2: Added automation to my IoT smart plug to make a call out to an astronomy service to detect sunset and if detected, turn on outdoor christmas lights.
- Day 3: Added 5 questions to p3 project  and updated project report.
- Day 4: Started with p4 lesson 1 and completed two quizzes. I went back to p2 and realized I missed quiz in section 11 (Unsupervised vs. Supervised Approaches) so completed that. I added another question for a total of 6 questions to p3 project in Appen dashboard to ensure that I include a test for each 19 data points, thus 117 / 19 = 6+ questions in total. 
- Day 5: Finished p4 lesson 1 including confusion matrix quiz. Starting to see AI practical uses everywhere including this robotic pool cleaner at YMCA. I think this pool cleaner is similar to the iRobot vacuum cleaner in that the same sensors are used to sense wall obstructions. “Transfer Learning” ML is probably used here to copy the pre-trained network for the first few layers but the output layer  is tuned to work in a pool environment like checking for mold for example. The YMCA pool is still closed due to covid but am excited nevertheless to see some activity on the pool deck. 
- Day 6: Started training my model for p4 lesson 2 project (currently running for 8 hours). I signed up for a Google Cloud Platform free-trial for 90 days and $390 to spend. This trial expires in Mar 2021. Created an AutoML Vision classification project and setup a standard Google Cloud Storage free-tier account in the us-west1 region (single region only) which will be used to store the CSV dataset that I upload to GCP. I picked 100 Chest X-Ray Images each for normal/pneumonia for my new AutoML dataset and uploaded the zipped file to GCP which is now importing the images into the dataset.
- Day 7: Completed the first model "Binary Classifier with Clean/Balanced Data" for p4 lesson 2 project.  The wording "score threshold" appears to have changed to "confidence threshold" on the GCP Vision dashboard so that confused my a little. The "TEST&USE" tab also shows as "Predict" in the lesson graphic which is incorrect. I don't see "Upload Image" so I assume I have to click on "Deploy Model" to actually run the test. This is where it starts incurring costs. So far I completed the AutoML Model Report for Binary Classifier with Clean/Balanced Data only.  I will add 3 additional models to the project next, with cleanunbalanced, dirtybalanced, and 3class datasets.
Also played around with GCP Vision API to OCR the handwriting from one of the student's notes. It generates a json file which I then extracted to a docx to better see the extracted text.
- Day 8: Created another dataset for p4 lesson 2 project containing 100 "normal" images and 300 "pneumonia" images to train the "Binary Classifier with Clean/UnBalanced Data" model. Also prepared the zip files for the other next two datasets, i.e. dirtybalanced and 3class. Just waiting for the cleanunbalanced dataset to finish training which could take a few hours. I entered codewars and finished a Kata in python. Currently considering https://adventofcode.com/ challenge for Day 4. I have updated my personal blog here https://aminsolutions.com/2020/12/60-days-of-udacity-bertelsmann.html.
- Day 9: Completed training he remaining 3 datasets for the cleanunbalanced, dirtybalanced, and 3class inside GCP. I recorded the confusion matrix for each one and answered the questions asked in the project report for each model. I am still working on how to correctly identify the binary classification (positive vs negative) for a matrix with 3 classes. The F1 score is also not calculated yet so I believe I need to upload a new dataset that only includes normal and one of the pneumonia classes in order to get a correct confusion matrix established. I'll do that next. I also completed two python challenges on https://adventofcode.com/, with the results posted on my github here https://github.com/chromilo/adventofcode. I might also setup my Raspberry Pi 3 in order to run some kaggle challenges next.
- Day 10: Uploaded new datasets to my GCP project to train and evaluate. I split the 3class model to include 3classviral and 3classbacterial comparing each one to a normal dataset to ensure there is less confusion. Calculated the F1 score given the new datasets. 
- Day 11: Started p5 lesson 1 on "Measuring Impact and Updating Models". Got to item 13 or 76% done. I followed up on peer reviews with uopeople and it seems they use proctoru which isn't free. An alternative is using Google Drive to apply rights management to the project document to prevent copying, printing, downloading of that project. This also would require a Google account so plagiarism can be tracked that way. Just some thoughts.
- Day 12: Drafted goals and objectives for study group #sg_pinoi_and_pin_ai for my filipino peoples. Also added a poly asking for a good time to meet. Read some of the SG Toolkit to get some ideas. 
- Day 13: Completed all the p5 lessons and quizzes. Started draft of capstone project but am still unsure of what to use for business proposal, whether I use an actual use case we can use at work, one I can use personally at home, or something that we can use at school for this udacity course.
- Day 14: Continued working on capstone project. Also tried to setup some last minute calls with #sg_pinoi_and_pin_ai study group but will likely continue next week as it's Christmas in the Philippines now. 
- Day 15: Reread p5 lessons and updated my github wiki https://github.com/chromilo/udacity-bertelsmann-scholarship/wiki. Trying to find another free ML service as an alternative to GCP AutoML as I have only $200 credits left. Planning to use the Titanic dataset from Kaggle. 
- Day 16: Created a new Google colab notebook to test training the Titanic dataset from the Kaggle challenge. Still undecided on business case for p5 project
- Day 17: Reviewed great summary notes from @Winsome Yuen for p5. Trying to get train.csv dataset working from the Kaggle titanic challenge. 
- Day 18: Will use company mid-year real estate prospectus generated by R&D team to come up with a capstone project proposal. Given the COVID pandemic is unlike any other pandemic, forecast the service-oriented jobs most heavily affected in the coming months using AI/ML to estimate US: https://bit.ly/3hDB8v3 CAN EN: https://bit.ly/2Y8Bulz 
- Day 19: Close to fixing the titanic dataset for the Kaggle challenge using Keras API to train, evaluate, and predict survivors from given test set. Just don't know how to set the value for the label for the test dataset so I joined the kaggle study group. I also setup a kickoff meeting for #sg_pinoi_and_pin_ai study group tomorrow afternoon at 3:30pm Pacific.  


# **Schedules**
- Applied to Student Leader Program Dec 13, 2020 https://docs.google.com/forms/d/e/1FAIpQLSc-I8qdzWbmrWC-tNUMh98wcVeNSHIAKxFYZKJDX4H__tIo-A/viewform
- Roster of student leaders picked https://docs.google.com/spreadsheets/d/1NFTqhBZbwjwbqwz76SbmdnfEjLmScRPIutp9NdogLnA/edit#gid=0


# **Resources**
- Community page https://bit.ly/bertelsmann-tech-community
- Group calendar https://calendar.google.com/calendar/u/0/embed?src=c_qj2i5dc35o5colbm6cjc0avlnk@group.calendar.google.com&ctz=America/Los_Angeles
- Airtable resources https://bit.ly/ai-resources-airtable. Fill out this form to submit a resource https://airtable.com/shrC3S83VgfpVnhu2
- Personal blog of scholarship experience https://www.aminsolutions.com/2020/12/60-days-of-udacity-bertelsmann.html

**AMA**
- Dec 8, 2020 https://docs.google.com/document/d/1a5S_XIAF7wSRbmSdarSyK6ll6tMvlcLQps234AihEdg/edit
- Dec 10, 2020 https://docs.google.com/document/d/e/2PACX-1vTsFAsU_ATUEjS8oalBLeM-HpZCY_xw18bZ_LkHYKrH2pzxhb_kEZFZ7hrfvJK19GYPNh71Ovtnmpoz/pub
- Dec 14, 2020 https://docs.google.com/document/d/1fCa1x5vfeS2GKswzaaUB6SSSVh39T2hRDbvgeV-eQoA/edit

**Study Groups**
- Request form https://sites.google.com/udacity.com/bertelsmann-tech-scholarship/community/study-groups
- New study group created called "Pinoi_and_Pin.ai"  

# ****Part 2 - Intro to AI****
- Accuracy = (True Positives + True Negatives) / All Samples
- Recall(sensitivity) = True Positives / (True Positives + False Negatives)
- Precision(specificity) = True Positives / (True Positives + False Positives)
- F1 score = (2 * (Precision * Recall)) / (Precision + Recall)


# ****Part 3 - Creating a Dataset****
## > Lesson 1
- Data annotation 
  - Airline tweet sentiments loaded into Appen.
  - bring unstructured, unlabeled data, to a desired, labeled output
## > Lesson 2
- Project in Xray medical annotation (link to project report removed to avoid any potential plagiarism)
- Unsupervised vs. Supervised Approaches

# ****Part 4 - Build a Model****
## > Lesson 1
- Modeling
  - Activation functions
  - Sigmoid function
  - Perceptron = 2 * Test + 1 * Grade - 18
  - Transfer Learning
  - Automated ML

## > Lesson 2
- Project to build a model (link to project report removed to avoid any potential plagiarism)
  - Free tier limits https://cloud.google.com/free/docs/gcp-free-tier?utm_source=google&utm_medium=email&utm_content=email1Bwelcome&utm_campaign=FY20-Q3-email1Bwelcome#free-tier-usage-limits
  - Activated GCP free-tier account.
  - Setup Google Cloud Storage free-tier account in us-west1, used to store the CSV dataset that I upload to GCP.
  - Uploaded 100 Chest X-Ray Images each for normal/pneumonia my new AutoMLDataset.
  - Run the model training for 8 hours. Training is free for 40 hours https://cloud.google.com/vision/automl/pricing?_ga=2.75213266.-1525791045.1605995915

# ****Part 5 - Measuring Impact and Updating Models****
## > Lesson 1 - Measuring Business Impact and Mitigating Bias

## > Lesson 2 - Video Annotation

## > Lesson 3 - Capstone Project