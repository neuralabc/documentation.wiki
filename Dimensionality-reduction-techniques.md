[draft version]

When handling large, high-dimensional datasets with many features, one frequently encounters the **Curse of Dimensionality**:  data points become sparser in higher dimensions. This is a problem because when there are insufficient data points for each dimension, we may overfit the data. 

The solution is to reduce the number of dimensions in our data. There are many different methods for doing this. First, we will discuss **Principal Component Analysis**, more commonly known as **PCA**:


From the original set of features, PCA extracts a smaller set of features called the *Principal Components* of the data. Each principal component is a weighted combination of each of the original features. The PCs aim to capture as much variance in the data as possible, while remaining orthogonal to each other. To get a sense of what this all means, watch the following animation (taken from StackExchange):


![PCA in action](https://i.stack.imgur.com/Q7HIP.gif)