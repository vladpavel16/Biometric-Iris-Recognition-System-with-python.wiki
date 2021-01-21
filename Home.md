Welcome to the Biometric-Iris-Recognition-System-with-python wiki!

!This project was conducted during university studies in colaboration with a colleague Badoi Ionut-Robert. You can find him at badoi_ionut22@yahoo.com

****Abstract~ In a biometric system a person is identified automatically by processing the unique features possessed by an individual. Iris recognition is one of the most accurate biometric detection system used today, because the iris patterns are highly distinctive with a high degree of freedom and are relatively stable over time. The iris recognition system captures an image of a person's eye, the iris in the image is then intended for segmentation and normalization, processes necessary to extract its features. Image characteristics, such as varying levels of pigmentation, brightness, contrast, overlapping eyelids or/and eyelashes over the iris and environmental circumstances, make iris segmentation a difficult task. Some major applications for this technology are related to security: access security, passport substituting, login procedure. This paper presents an idea of an iris recognition system used to detect the features of the human iris and also its performance as a biometric identification method.****
****

To run the application you must install some open source python libraries:
*numpy ---> https://phoenixnap.com/kb/install-numpy; used to add support for large, multi-dimensional arrays and matrices, along with a large collection of high-level mathematical functions to operate on these arrays
*math  ---> https://pypi.org/project/python-math/ ;used to access mathematical functions
*scikit --->https://scikit-image.org/docs/dev/install.html or "pip install scikit-image" ;used to filter images 
*opencv --->https://pypi.org/project/opencv-python/ ; used for image processing
*matplotlib ---> https://matplotlib.org/3.1.1/users/installing.html ; used to create static and interactive visualizations

Inside code documentation is provided but for a better understanding of algorithm structure and purpose and functionality check the Algorithm_Doc pdf.

Two images of two different people's eye have been used to train the algorithm; results of it shows the segmentation of the iris, normalization and feautrues extraction.

NOTE! If .py file doesn't not run or close when running, please use IDLE or another IDE.