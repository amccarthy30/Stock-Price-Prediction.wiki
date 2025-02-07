Welcome to the Stock-Price-Prediction wiki!

**Introduction**

Microsoft Corporation (MSFT) is one of the largest technology companies in the world, with a market capitalization of over $2 trillion. As a leading provider of software, hardware, and cloud services, Microsoft's performance is closely watched by investors, analysts, and market participants.

In this context, predicting Microsoft's stock price movements can be of great interest to traders, investors, and financial analysts. Predicting stock prices is a challenging task that involves analyzing various economic and financial indicators, company-specific data, news events, and market trends, among other factors.

In recent years, machine learning has emerged as a powerful tool for predicting stock prices, using algorithms that can learn from historical data to identify patterns and make predictions about future prices. Machine learning models can analyze large amounts of data, including news articles, social media sentiment, and economic indicators, to generate predictions with high accuracy. However, stock price prediction is a complex and uncertain task, and machine learning models must be carefully designed and evaluated to avoid overfitting and improve performance. 

**Data Exploration**

The historical stock price data for Microsoft (MSFT) was collected from Yahoo Finance using the yfinance library within pandas. This extracted 9348 row of data and 7 columns including open price, highest price, lowest price, closing price, volume, dividends, and stock splits. For the purpose of our prediction only closing price was utilized panning the time frame January 1st, 2013 to March 31st, 2023. The closing price is the last price at which the stock is traded during the regular trading day. A stock’s closing price is the standard benchmark used by investors to track its performance over time. The data was split 80:20 for train and test set. 

<img width="318" alt="image" src="https://github.com/user-attachments/assets/9362c003-26a1-4015-b058-de7bf0997829" />

Figure 1 


**Trend Indicators** <br/>

_Simple Moving Average_ <br/>
Simple moving averages (SMAs) are used to chart the long-term trajectory of a stock or other security, while ignoring the noise of day-to-day price movements. This allows MSFT_dfaders to compare medium- and long-term MSFT_dfends over a larger time horizon. For example, if the 200-day SMA of a security fall below its 50-day SMA, this is usually interpreted as a bearish death cross pattern and a signal of further declines. The opposite pattern, the golden cross, indicates potential for a market rally. The SMA for our data was calculated using a window size of both 30 and 60. 

<img width="421" alt="image" src="https://github.com/user-attachments/assets/7d58ed20-78ce-49c8-af33-ecf1765b7e39" />

Figure 2

_Exponential Moving Average_ <br/>
Exponential Moving Average (EMA) is a technical analysis indicator that places greater weight on recent price data points, compared to Simple Moving Average (SMA) which considers all data points equally. EMA is calculated by taking a weighted average of the closing prices over a specified time period, with more weight given to the most recent price data points. The weightage is determined by the chosen smoothing factor or the span, which can be adjusted based on the trader's preference. EMA is often used to identify trends and potential buy/sell signals, as it responds more quickly to changes in the market compared to SMA. Similarly, to the SMA, EMA was calculated using the window sizes 30 and 60. 

<img width="405" alt="image" src="https://github.com/user-attachments/assets/5c0ec2b0-e8a9-4959-a2c1-509d2f274a15" />
 
Figure 3

_Neural Prophet_<br/>
Neural Prophet is a deep learning time series forecasting library that uses neural networks to model and predict time series data. It is based on the PyTorch library and is capable of modeling complex time series data, including seasonal and non-linear trends, and can handle missing data as well. Neural Prophet provides a simple and intuitive API for training, evaluation, and prediction of time series models. It is also highly customizable, allowing users to specify their own model architectures and loss functions. In the context of stock prediction, Neural Prophet can be used to build and train neural network models to forecast stock prices based on historical stock data.

The first prophet model casts predictions for the next year. The model is trained for 147 epochs, with a learning rate selected based on a range test. The output of the model is then used to generate predictions for the future data, which is plotted against the actual data to visualize the forecasted trend. Respectively, model 2 makes predictions for the next 60 days. 

<img width="346" alt="image" src="https://github.com/user-attachments/assets/f62be3b7-3d99-4ffd-8da3-671252b4235e" />

Prophet 1

<img width="312" alt="image" src="https://github.com/user-attachments/assets/28eae144-58e7-4ab5-8c84-964db16ef223" />
 
Prophet 2

To evaluate the metrics of the prophet models the values of four metrics were used: SmoothL1Loss, MAE, RMSE, and RegLoss. These metrics are commonly used to evaluate the accuracy of time-series models. The results show the values for each metric at each epoch during the training process. The metrics decrease over time as the model learns to make better predictions. In the final epoch, the model achieved a SmoothL1Loss of 0.001211, an MAE of 8.153888, an RMSE of 12.904163, and a RegLoss of 0.0. These metrics indicate that the model is making accurate predictions on the given data.

<img width="276" alt="image" src="https://github.com/user-attachments/assets/7b8cccad-baef-4f5e-afed-98341b9af2e6" />
 
Figure 4

**RNN Models**<br/>

**LSTM**<br/>
LSTM stands for Long Short-Term Memory and is a type of neural network architecture that is commonly used for processing sequential data, such as time series. It was designed to address the vanishing gradient problem that can occur in traditional recurrent neural networks (RNNs) when trying to learn long-term dependencies in data. LSTM networks consist of memory cells that can selectively remember or forget information, allowing them to maintain information over long periods of time. They are commonly used in applications such as speech recognition, natural language processing, and time series forecasting.

Our model shows the architecture of the LSTM neural network model used for time series forecasting. It has two LSTM layers with 50 neurons each, followed by dropout layers with a rate of 0.2 to prevent overfitting. The output of the second LSTM layer is passed through two fully connected dense layers, one with 25 units and the other with a single unit, which produces the final predicted value. The total number of trainable parameters in the model is 31,901. The optimizer used for training the model is Adam, and the loss function is mean squared error, with mean absolute error also being tracked as a metric during training. 

<img width="138" alt="image" src="https://github.com/user-attachments/assets/46607455-5822-444d-8e5c-aac788e88434" />

Figure 5

_Results_<br/>
The model appears to perform well in terms of both training and validation loss (measured by mean squared error) and mean absolute error. The loss and MAE both decrease over time, indicating that the model is learning and improving as it trains. The training loss (0.000068) and validation loss (0.000398) are both very low, which suggests that the model is fitting the data well and is not overfitting to the training data. The mean absolute error (MAE) measures the average absolute difference between the predicted and actual values, and the low MAE values (0.0058 for training and 0.0145 for validation) indicate that the model's predictions are generally close to the true values. 

Performance Metrics:
Mean Absolute Error = 0.00608946243301034
Loss = 7.177415682235733e-05
RMSE:  2.0462493600197207
MSE:  4.1871364433811165
R2:  0.9233665109977625
  
<img width="220" alt="image" src="https://github.com/user-attachments/assets/5dae828c-492f-4bc5-9eee-08bea152cdc0" />
<img width="223" alt="image" src="https://github.com/user-attachments/assets/ba97210f-c583-4765-a3fd-f008f4b3a86f" />

Figure 6

<img width="353" alt="image" src="https://github.com/user-attachments/assets/35d56498-df65-4080-8239-10a9d8f6e323" />
 
Figure 7 
 
<img width="468" alt="image" src="https://github.com/user-attachments/assets/d111fe1a-a35e-44b0-9b71-0c966e57a788" />

Figure 8 



**CNN LSTM**<br/>
CNN-LSTM is a hybrid neural network architecture that combines Convolutional Neural Networks (CNNs) and Long Short-Term Memory (LSTM) networks. The CNN component processes input sequences by learning and extracting relevant features from them, and the LSTM component uses these features to model the temporal dependencies and capture long-term dependencies between inputs. The output of the CNN is fed to the LSTM as a sequence of feature maps, which are then processed by the LSTM layer. The CNN-LSTM architecture is commonly used for time-series data analysis, such as speech recognition and video analysis, where the input data has both spatial and temporal dimensions.

This model defines a sequential neural network model composed of several layers including a Conv1D layer, a MaxPooling1D layer, two LSTM layers, and a Dense layer. The model takes a 3D input tensor of shape (batch_size, timesteps, input_dim) where batch_size is the number of samples in each batch, timesteps is the length of each input sequence, and input_dim is the number of features in each input sample.

The Conv1D layer applies 64 filters of size 3 to the input tensor and uses the hyperbolic tangent activation function. The MaxPooling1D layer then applies max pooling with a pool size of 2. Next, two LSTM layers are added with 50 units each and using the hyperbolic tangent activation function. The return_sequences parameter of the first LSTM layer is set to True, which means that the output of this layer will be a 3D tensor which will be passed as input to the next LSTM layer. Finally, a Dense layer with a single unit is added to output the predicted value. The model is compiled using the Adam optimizer and mean squared error (MSE) as the loss function. Additionally, mean absolute error (MAE) is specified as a metric to monitor during training.

<img width="121" alt="image" src="https://github.com/user-attachments/assets/3261bb68-026c-4874-bd40-f699f61b1e1e" />
 
Figure 9

_Results_<br/>
The results show the training and validation loss (measured by mean squared error, MSE) and mean absolute error (MAE) for each epoch of the neural network model. The training loss and MAE decrease gradually with each epoch, indicating that the model is improving its fit to the training data. The validation loss and MAE also decrease, but not as consistently as the training loss, indicating some overfitting of the model to the training data.

The best validation loss and MAE are achieved in epoch 3 with a loss of 7.0972e-04 and MAE of 0.0190. The model then has a slight increase in validation loss and MAE for several epochs before a slight decrease in epoch 7. After that, the validation loss and MAE generally increase or remain stagnant, indicating the model may have started to overfit the data. 

Performance Metrics:
MAE = 0.003856693161651492
LOSS = 2.8419215595931746e-05
RMSE:  14.491268002408223
MSE:  209.9968483176204
R2:  0.6760112846567832

<img width="223" alt="image" src="https://github.com/user-attachments/assets/3c44b42c-6e7e-4a17-a0bc-783d855c5f4c" />
<img width="223" alt="image" src="https://github.com/user-attachments/assets/d5e1446a-b685-46bf-8998-0898a7a97074" />

Figure 10

<img width="371" alt="image" src="https://github.com/user-attachments/assets/fe34f001-2ae9-41e7-938b-a1c8984c9e14" />
 
Figure 11

<img width="468" alt="image" src="https://github.com/user-attachments/assets/a0461255-b0b5-49bc-b74e-c0eaf26bc095" />
 
Figure 12

**BiLSTM**<br/>
Bidirectional LSTM (BiLSTM) is a type of neural network architecture that consists of two separate LSTMs, one processing the input sequence in a forward direction and the other in a backward direction. By combining information from both directions, BiLSTMs can capture more complex temporal patterns and dependencies in sequential data, making them especially useful for tasks such as speech recognition, natural language processing, and time series forecasting.

This model compiles a Sequential model in Keras for a bidirectional LSTM neural network with 50 hidden units and 'tanh' activation function. The input shape of the network is (number of time steps, 1) and it includes a dropout layer with a rate of 0.2. The model is then compiled with mean squared error (MSE) loss function, Adam optimizer and mean absolute error (MAE) as a metric. The summary function displays the architecture of the model including the layers, the output shape of each layer, the number of parameters in the model, and other information.

<img width="168" alt="image" src="https://github.com/user-attachments/assets/5ccc7a22-87f6-431f-880f-db382d480066" />
 
Figure 13

_Results_<br/>
As the number of epochs increases, the model becomes better at predicting the time series data, which is reflected in the decrease of the loss and MAE. In this case, we can see that the loss and MAE decrease rapidly in the first few epochs, and then begin to level off, suggesting that the model may have reached its optimal performance. The final values of the loss and MAE on the validation data are 0.0006 and 0.0151 respectively. These values indicate that the model can predict the time series data with a high degree of accuracy, as the MAE is relatively small compared to the range of the time series data. 

Performance Metrics:
MAE = 0.0049415649846196175
LOSS = 4.929312490276061e-05
RMSE:  6.270157067752579
MSE:  39.31486965428762
R2:  0.8685028494168638

<img width="223" alt="image" src="https://github.com/user-attachments/assets/c843bd40-cd79-4bea-8ab2-eea3299562c5" />
<img width="223" alt="image" src="https://github.com/user-attachments/assets/b0c18cc1-a35f-4beb-a5f5-404f7928b2a0" />
   
Figure 14

<img width="405" alt="image" src="https://github.com/user-attachments/assets/162e5d15-5784-41e2-b2f9-22bd122c4fce" />

Figure 15

<img width="468" alt="image" src="https://github.com/user-attachments/assets/668b044c-1783-4734-9224-6aea78d1cc2d" />

Figure 16

**CNN BiLSTM**<br/>
Similarly, to CNN-LSTM, CNN-BiLSTM is a type of deep learning model that combines two popular neural network architectures: Convolutional Neural Networks (CNNs) and Bidirectional Long Short-Term Memory (BiLSTM) networks. The CNN layers in the model extract important features from input data by sliding a filter over it, while the BiLSTM layers capture the sequence information by processing it in both forward and backward directions. The combination of these two architectures allows CNN-BiLSTM to effectively process both spatial and sequential information, making it well-suited for tasks such as image captioning, sentiment analysis, and speech recognition.

The CNN-BiLSTM builds a sequential model using Keras with four layers. The first layer is a one-dimensional convolutional layer with 64 filters and a kernel size of 3, with the hyperbolic tangent activation function. The input shape of the layer is defined by the shape of the training data. The second layer is a max-pooling layer with a pool size of 2. The third layer is a bidirectional LSTM layer with 64 units, which returns sequences. A dropout layer is added to randomly exclude 20% of the neurons during training to prevent overfitting. The fourth layer is another bidirectional LSTM layer with 64 units, which does not return sequences. Finally, a dense layer with one unit is added to produce the model's output. The model is compiled using the mean squared error loss function, the Adam optimizer, and the mean absolute error metric.

<img width="141" alt="image" src="https://github.com/user-attachments/assets/ca7aa8a4-a285-481e-945e-a62810fc96e4" />
 
Figure 17

_Results_<br/>
The results suggest that the model is performing well in terms of minimizing the loss function and improving the mean absolute error on both the training and validation sets. Over the 50 epochs, the loss and MAE on both sets are decreasing, indicating that the model is learning from the training data and generalizing well to the validation data. The training loss started at 0.0013 and decreased to 2.2957e-05, while the validation loss started at 0.0009 and decreased to 0.0002. The MAE on the training set started at 0.0209 and decreased to 0.0023, while the MAE on the validation set started at 0.0230 and decreased to 0.0145. These values suggest that the model is successfully learning the patterns in the data and making accurate predictions.

Performance Metrics:
MAE = 0.0037112226709723473
LOSS = 2.6556523152976297e-05
RMSE:  17.294883772470417
MSE:  299.1130047032606
R2:  0.5765541678562096

<img width="223" alt="image" src="https://github.com/user-attachments/assets/7207aa9b-40a9-471f-8648-08823245c95a" />
<img width="223" alt="image" src="https://github.com/user-attachments/assets/618ac486-da10-49c6-ba8b-a3b02a8e463a" />
  
Figure 18

<img width="365" alt="image" src="https://github.com/user-attachments/assets/c6c456f5-163a-45e1-a04d-6314fc11eb77" />

Figure 19

<img width="428" alt="image" src="https://github.com/user-attachments/assets/d3e58d49-454c-4698-9012-3f775926a0d8" />
 
Figure 20

**GRU**<br/>
GRU stands for Gated Recurrent Unit, which is a type of recurrent neural network (RNN) architecture. It was introduced by Cho et al. in 2014 as a modification to the original recurrent neural network (RNN) to address the vanishing gradient problem. GRU units typically have fewer parameters than other types of RNNs, making them computationally efficient, while still being able to capture long-term dependencies in sequences. They achieve this by incorporating gating mechanisms that regulate the flow of information in and out of the cell state, allowing the network to selectively update or forget information based on the input.

This GRU-based neural network model has a total of 53,901 parameters. It consists of four GRU layers, each with 50 units and the activation function 'tanh'. The first three GRU layers return sequences, while the fourth one returns only the last output. There is a dropout layer with a rate of 0.2 after the fourth GRU layer to prevent overfitting. The output layer is a single neuron with a linear activation function. The model was compiled with the mean squared error (MSE) loss function, the Adam optimizer, and the mean absolute error (MAE) metric.

<img width="122" alt="image" src="https://github.com/user-attachments/assets/a96cd9e9-5667-45af-bd18-7ce10e6e35a4" />
  
Figure 21

_Results_<br/>
The model performed quite well with both the training and validation loss and MAE decreasing over the epochs. However, the validation loss and MAE are slightly worse than the training loss and MAE. The validation MAE reached a minimum of 0.0118 after 14 epochs before gradually increasing again, indicating that the model may have started to overfit to the training data.

Performance Metrics:
MAE = 0.004897931590676308
LOSS = 4.8686317313695326e-05
RMSE:  2.454215010855962
MSE:  6.0231713195107295
R2:  0.9585839154493931

<img width="223" alt="image" src="https://github.com/user-attachments/assets/fb2e9388-3742-464a-850c-fcc07367d4fa" />
<img width="223" alt="image" src="https://github.com/user-attachments/assets/3ab1e7a7-a352-4ffe-a60f-55e890804a0a" />
    
Figure 22

<img width="377" alt="image" src="https://github.com/user-attachments/assets/7595c3c5-982c-4651-b01d-4e17dcc0e8c0" />
  
Figure 23

<img width="406" alt="image" src="https://github.com/user-attachments/assets/133faf43-ca96-4862-8dee-369a69cbdc32" />

Figure 24

Conclusion
Based on the given performance metrics, it is difficult to make a clear determination on which model performed the best, as different metrics can give different insights into the performance of a model. However, comparing the MAE, RMSE, and R2 scores of the five models, we concluded that the GRU model performed the best, with relatively low MAE and RMSE, and the highest R2 score. It can also be compared to the LSTM model, which has a slightly lower MSE but a lower R2. 
In conclusion, we have discussed many different types of recurrent neural network models for time-series forecasting. These models have shown promising results in accurately predicting future values based on past observations in various applications, including speech recognition, natural language processing, and video analysis. Each model has a unique architecture that combines different types of layers and techniques to capture long-term dependencies and extract relevant features from input data. 
Overall, these models have demonstrated high accuracy in time-series forecasting tasks, with low mean squared error and mean absolute error values. However, in the future, it is important to monitor for overfitting and choose appropriate hyperparameters and optimization methods to ensure that the model is generalizing well to new data.


