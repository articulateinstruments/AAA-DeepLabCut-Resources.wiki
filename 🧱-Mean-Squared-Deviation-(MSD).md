Mean Squared Deviation (MSD), also known as Mean Squared Error (MSE) or Mean Squared Distance, is an [Analysis Value](https://github.com/search?q=org%3Aarticulateinstruments+analysis+OR+value&type=wikis) that lets you compare how close together 2 splines are. 

You must choose 2 splines to compare. It takes each spline and divides it into 100 equally spaced points, then iterates pairwise over the points and calculates the squared distance between them, then reducing the results by summation, like so:

<img width="203" height="55" alt="image" src="https://github.com/user-attachments/assets/005247cb-3c9e-4fc5-b2be-7e73b057c154" />

This gives you an idea of how close together the 2 splines are on average.