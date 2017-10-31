Welcome to the moleAgnose wiki!

This section is our personal diray. In this diary we will document our meetings(with and withour Assaf), code improvments (based on commits), etc.
***
The following documentations are written restospective as part of College demand to keep personal diary for the project
### Meeting
**Date:** 12.9.17 <br/>
**Time:** 10:00<br/>
**Location:** Assaf's office at the College. <br/>
**Attendees:** Assaf Spanier, Shai Lehmann, Omri Terem. <br/>
In this meeting we discused Assaf about the project. Back at that time we didn't know which path to choose - developing an application or perform a research about melanoma. Assaf pointed out the three main tasks in melanoma detection - lesion segmentation, lesion dermoscopic feature extraction and lesion classification. Each task can be a research project by it's own, we needed to think twice which direction we want. We explained Assaf that we have no prgramming experience with Android and computer vision (using OpenCV) but we are willing and highly motivated, and with the right guidness we will be able to succeed. We had concerns regarding a research project, so in the end we decided to try develop an Android application. Assaf asked us to write some code and see if we can handle Android and OpenCV, and after "some" prototype email him back and report our progress.
***
**Date:** 18.9.17 <br/>
New repository was created. 
For innitial commint we wrote simple Android application for taking/loading pictures from gallery and presenting them for user. We build a basic UI. We started working the mole segment by applying static threshold and finding contours.
***
**Date:** 20.9.17 <br/>
Seprate the Analyze process to other thread by using AsyncTask. that meant to prevent locking the main gui while the image is process.

***




