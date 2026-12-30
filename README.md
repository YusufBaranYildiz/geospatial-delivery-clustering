{
 "metadata": {
  "kernelspec": {
   "language": "python",
   "display_name": "Python 3",
   "name": "python3"
  },
  "language_info": {
   "name": "python",
   "version": "3.13.18",
   "mimetype": "text/x-python",
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "pygments_lexer": "ipython3",
   "nbconvert_exporter": "python",
   "file_extension": ".py"
  },
  "kaggle": {
   "accelerator": "none",
   "dataSources": [],
   "dockerImageVersionId": 28755,
   "isInternetEnabled": false,
   "language": "python",
   "sourceType": "notebook",
   "isGpuEnabled": false
  }
 },
 "nbformat_minor": 4,
 "nbformat": 4,
 "cells": [
  {
   "cell_type": "markdown",
   "source": [
    "## Amaç\n",
    "\n",
    "Bu çalışmanın amacı, Zomato teslimat noktalarını konum ve operasyonel özelliklerine göre coğrafi kümelerde incelemektir. Ham veri Hindistan koordinat aralığı, eksik değerler ve aykırı biçimler bakımından temizlenmiş, sayısal değişkenler ölçeklendirilmiş ve KMeans ile farklı küme sayıları silhouette skoru üzerinden değerlendirilmiştir."
   ],
   "metadata": {}
  },
  {
   "cell_type": "code",
   "source": "# This Python 3 environment comes with many helpful analytics libraries installed\n# It is defined by the kaggle/python Docker image: https://github.com/kaggle/docker-python\n# For example, here's several helpful packages to load\n\nimport numpy as np # linear algebra\nimport pandas as pd # data processing, CSV file I/O (e.g. pd.read_csv)\n\n",
   "metadata": {
    "_uuid": "8f2839f25d086af736a60e9eeb907d3b93b6e0e5",
    "_cell_guid": "b1076dfc-b9ad-4769-8c92-a6c4dae69d19",
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:15:20.381762Z",
     "iopub.execute_input": "2026-12-28T16:15:20.382392Z",
     "iopub.status.idle": "2026-12-28T16:15:21.896548Z",
     "shell.execute_reply.started": "2026-12-28T16:15:20.382351Z",
     "shell.execute_reply": "2026-12-28T16:15:21.895222Z"
    }
   },
   "outputs": [],
   "execution_count": 1
  },
  {
   "cell_type": "raw",
   "source": "df=pd.read_csv(\"/kaggle/input/datasets/yusufbaranyildiz/geo-clustering/train.csv\")",
   "metadata": {}
  },
  {
   "cell_type": "code",
   "source": "df=pd.read_csv(\"/kaggle/input/datasets/yusufbaranyildiz/geo-clustering/train.csv\")",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:29:33.624746Z",
     "iopub.execute_input": "2026-12-28T16:29:33.626019Z",
     "iopub.status.idle": "2026-12-28T16:29:34.556094Z",
     "shell.execute_reply.started": "2026-12-28T16:29:33.625972Z",
     "shell.execute_reply": "2026-12-28T16:29:34.554898Z"
    }
   },
   "outputs": [],
   "execution_count": 2
  },
  {
   "cell_type": "code",
   "source": "df.head()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:39:55.541452Z",
     "iopub.execute_input": "2026-12-28T16:39:55.541956Z",
     "iopub.status.idle": "2026-12-28T16:39:55.601125Z",
     "shell.execute_reply.started": "2026-12-28T16:39:55.541906Z",
     "shell.execute_reply": "2026-12-28T16:39:55.600227Z"
    }
   },
   "outputs": [
    {
     "execution_count": 3,
     "output_type": "execute_result",
     "data": {
      "text/plain": "        ID Delivery_person_ID Delivery_person_Age Delivery_person_Ratings  \\\n0  0x4607     INDORES13DEL02                   37                     4.9   \n1  0xb379     BANGRES18DEL02                   34                     4.5   \n2  0x5d6d     BANGRES19DEL01                   23                     4.4   \n3  0x7a6a    COIMBRES13DEL02                   38                     4.7   \n4  0x70a2     CHENRES12DEL01                   32                     4.6   \n\n   Restaurant_latitude  Restaurant_longitude  Delivery_location_latitude  \\\n0            22.745049             75.892471                   22.765049   \n1            12.913041             77.683237                   13.043041   \n2            12.914264             77.678400                   12.924264   \n3            11.003669             76.976494                   11.053669   \n4            12.972793             80.249982                   13.012793   \n\n   Delivery_location_longitude  Order_Date Time_Orderd Time_Order_picked  \\\n0                    75.912471  19-03-2022    11:30:00          11:45:00   \n1                    77.813237  25-03-2022    19:45:00          19:50:00   \n2                    77.688400  19-03-2022    08:30:00          08:45:00   \n3                    77.026494  05-04-2022    18:00:00          18:10:00   \n4                    80.289982  26-03-2022    13:30:00          13:45:00   \n\n       Weatherconditions Road_traffic_density  Vehicle_condition  \\\n0       conditions Sunny                High                   2   \n1      conditions Stormy                 Jam                   2   \n2  conditions Sandstorms                 Low                   0   \n3       conditions Sunny              Medium                   0   \n4      conditions Cloudy                High                   1   \n\n  Type_of_order Type_of_vehicle multiple_deliveries Festival            City  \\\n0        Snack      motorcycle                    0      No           Urban    \n1        Snack         scooter                    1      No   Metropolitian    \n2       Drinks      motorcycle                    1      No           Urban    \n3       Buffet      motorcycle                    1      No   Metropolitian    \n4        Snack         scooter                    1      No   Metropolitian    \n\n  Time_taken(min)  \n0        (min) 24  \n1        (min) 33  \n2        (min) 26  \n3        (min) 21  \n4        (min) 30  ",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>ID</th>\n      <th>Delivery_person_ID</th>\n      <th>Delivery_person_Age</th>\n      <th>Delivery_person_Ratings</th>\n      <th>Restaurant_latitude</th>\n      <th>Restaurant_longitude</th>\n      <th>Delivery_location_latitude</th>\n      <th>Delivery_location_longitude</th>\n      <th>Order_Date</th>\n      <th>Time_Orderd</th>\n      <th>Time_Order_picked</th>\n      <th>Weatherconditions</th>\n      <th>Road_traffic_density</th>\n      <th>Vehicle_condition</th>\n      <th>Type_of_order</th>\n      <th>Type_of_vehicle</th>\n      <th>multiple_deliveries</th>\n      <th>Festival</th>\n      <th>City</th>\n      <th>Time_taken(min)</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>0</th>\n      <td>0x4607</td>\n      <td>INDORES13DEL02</td>\n      <td>37</td>\n      <td>4.9</td>\n      <td>22.745049</td>\n      <td>75.892471</td>\n      <td>22.765049</td>\n      <td>75.912471</td>\n      <td>19-03-2022</td>\n      <td>11:30:00</td>\n      <td>11:45:00</td>\n      <td>conditions Sunny</td>\n      <td>High</td>\n      <td>2</td>\n      <td>Snack</td>\n      <td>motorcycle</td>\n      <td>0</td>\n      <td>No</td>\n      <td>Urban</td>\n      <td>(min) 24</td>\n    </tr>\n    <tr>\n      <th>1</th>\n      <td>0xb379</td>\n      <td>BANGRES18DEL02</td>\n      <td>34</td>\n      <td>4.5</td>\n      <td>12.913041</td>\n      <td>77.683237</td>\n      <td>13.043041</td>\n      <td>77.813237</td>\n      <td>25-03-2022</td>\n      <td>19:45:00</td>\n      <td>19:50:00</td>\n      <td>conditions Stormy</td>\n      <td>Jam</td>\n      <td>2</td>\n      <td>Snack</td>\n      <td>scooter</td>\n      <td>1</td>\n      <td>No</td>\n      <td>Metropolitian</td>\n      <td>(min) 33</td>\n    </tr>\n    <tr>\n      <th>2</th>\n      <td>0x5d6d</td>\n      <td>BANGRES19DEL01</td>\n      <td>23</td>\n      <td>4.4</td>\n      <td>12.914264</td>\n      <td>77.678400</td>\n      <td>12.924264</td>\n      <td>77.688400</td>\n      <td>19-03-2022</td>\n      <td>08:30:00</td>\n      <td>08:45:00</td>\n      <td>conditions Sandstorms</td>\n      <td>Low</td>\n      <td>0</td>\n      <td>Drinks</td>\n      <td>motorcycle</td>\n      <td>1</td>\n      <td>No</td>\n      <td>Urban</td>\n      <td>(min) 26</td>\n    </tr>\n    <tr>\n      <th>3</th>\n      <td>0x7a6a</td>\n      <td>COIMBRES13DEL02</td>\n      <td>38</td>\n      <td>4.7</td>\n      <td>11.003669</td>\n      <td>76.976494</td>\n      <td>11.053669</td>\n      <td>77.026494</td>\n      <td>05-04-2022</td>\n      <td>18:00:00</td>\n      <td>18:10:00</td>\n      <td>conditions Sunny</td>\n      <td>Medium</td>\n      <td>0</td>\n      <td>Buffet</td>\n      <td>motorcycle</td>\n      <td>1</td>\n      <td>No</td>\n      <td>Metropolitian</td>\n      <td>(min) 21</td>\n    </tr>\n    <tr>\n      <th>4</th>\n      <td>0x70a2</td>\n      <td>CHENRES12DEL01</td>\n      <td>32</td>\n      <td>4.6</td>\n      <td>12.972793</td>\n      <td>80.249982</td>\n      <td>13.012793</td>\n      <td>80.289982</td>\n      <td>26-03-2022</td>\n      <td>13:30:00</td>\n      <td>13:45:00</td>\n      <td>conditions Cloudy</td>\n      <td>High</td>\n      <td>1</td>\n      <td>Snack</td>\n      <td>scooter</td>\n      <td>1</td>\n      <td>No</td>\n      <td>Metropolitian</td>\n      <td>(min) 30</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 3
  },
  {
   "cell_type": "code",
   "source": "df.isnull().sum()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:42:02.586581Z",
     "iopub.execute_input": "2026-12-28T16:42:02.586971Z",
     "iopub.status.idle": "2026-12-28T16:42:02.634090Z",
     "shell.execute_reply.started": "2026-12-28T16:42:02.586944Z",
     "shell.execute_reply": "2026-12-28T16:42:02.632974Z"
    }
   },
   "outputs": [
    {
     "execution_count": 4,
     "output_type": "execute_result",
     "data": {
      "text/plain": "ID                             0\nDelivery_person_ID             0\nDelivery_person_Age            0\nDelivery_person_Ratings        0\nRestaurant_latitude            0\nRestaurant_longitude           0\nDelivery_location_latitude     0\nDelivery_location_longitude    0\nOrder_Date                     0\nTime_Orderd                    0\nTime_Order_picked              0\nWeatherconditions              0\nRoad_traffic_density           0\nVehicle_condition              0\nType_of_order                  0\nType_of_vehicle                0\nmultiple_deliveries            0\nFestival                       0\nCity                           0\nTime_taken(min)                0\ndtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 4
  },
  {
   "cell_type": "code",
   "source": "df.shape",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:42:24.287852Z",
     "iopub.execute_input": "2026-12-28T16:42:24.288690Z",
     "iopub.status.idle": "2026-12-28T16:42:24.294819Z",
     "shell.execute_reply.started": "2026-12-28T16:42:24.288658Z",
     "shell.execute_reply": "2026-12-28T16:42:24.293799Z"
    }
   },
   "outputs": [
    {
     "execution_count": 5,
     "output_type": "execute_result",
     "data": {
      "text/plain": "(45593, 20)"
     },
     "metadata": {}
    }
   ],
   "execution_count": 5
  },
  {
   "cell_type": "code",
   "source": "df.describe()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:43:17.112713Z",
     "iopub.execute_input": "2026-12-28T16:43:17.113495Z",
     "iopub.status.idle": "2026-12-28T16:43:17.159518Z",
     "shell.execute_reply.started": "2026-12-28T16:43:17.113450Z",
     "shell.execute_reply": "2026-12-28T16:43:17.158362Z"
    }
   },
   "outputs": [
    {
     "execution_count": 6,
     "output_type": "execute_result",
     "data": {
      "text/plain": "       Restaurant_latitude  Restaurant_longitude  Delivery_location_latitude  \\\ncount         45593.000000          45593.000000                45593.000000   \nmean             17.017729             70.231332                   17.465186   \nstd               8.185109             22.883647                    7.335122   \nmin             -30.905562            -88.366217                    0.010000   \n25%              12.933284             73.170000                   12.988453   \n50%              18.546947             75.898497                   18.633934   \n75%              22.728163             78.044095                   22.785049   \nmax              30.914057             88.433452                   31.054057   \n\n       Delivery_location_longitude  Vehicle_condition  \ncount                 45593.000000       45593.000000  \nmean                     70.845702           1.023359  \nstd                      21.118812           0.839065  \nmin                       0.010000           0.000000  \n25%                      73.280000           0.000000  \n50%                      76.002574           1.000000  \n75%                      78.107044           2.000000  \nmax                      88.563452           3.000000  ",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>Restaurant_latitude</th>\n      <th>Restaurant_longitude</th>\n      <th>Delivery_location_latitude</th>\n      <th>Delivery_location_longitude</th>\n      <th>Vehicle_condition</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>count</th>\n      <td>45593.000000</td>\n      <td>45593.000000</td>\n      <td>45593.000000</td>\n      <td>45593.000000</td>\n      <td>45593.000000</td>\n    </tr>\n    <tr>\n      <th>mean</th>\n      <td>17.017729</td>\n      <td>70.231332</td>\n      <td>17.465186</td>\n      <td>70.845702</td>\n      <td>1.023359</td>\n    </tr>\n    <tr>\n      <th>std</th>\n      <td>8.185109</td>\n      <td>22.883647</td>\n      <td>7.335122</td>\n      <td>21.118812</td>\n      <td>0.839065</td>\n    </tr>\n    <tr>\n      <th>min</th>\n      <td>-30.905562</td>\n      <td>-88.366217</td>\n      <td>0.010000</td>\n      <td>0.010000</td>\n      <td>0.000000</td>\n    </tr>\n    <tr>\n      <th>25%</th>\n      <td>12.933284</td>\n      <td>73.170000</td>\n      <td>12.988453</td>\n      <td>73.280000</td>\n      <td>0.000000</td>\n    </tr>\n    <tr>\n      <th>50%</th>\n      <td>18.546947</td>\n      <td>75.898497</td>\n      <td>18.633934</td>\n      <td>76.002574</td>\n      <td>1.000000</td>\n    </tr>\n    <tr>\n      <th>75%</th>\n      <td>22.728163</td>\n      <td>78.044095</td>\n      <td>22.785049</td>\n      <td>78.107044</td>\n      <td>2.000000</td>\n    </tr>\n    <tr>\n      <th>max</th>\n      <td>30.914057</td>\n      <td>88.433452</td>\n      <td>31.054057</td>\n      <td>88.563452</td>\n      <td>3.000000</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 6
  },
  {
   "cell_type": "code",
   "source": "df = df[(df['Restaurant_latitude'].between(6, 38)) & (df['Restaurant_longitude'].between(68, 98)) & (df['Delivery_location_latitude'].between(6, 38)) & (df['Delivery_location_longitude'].between(68, 98))]",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:47:22.810998Z",
     "iopub.execute_input": "2026-12-28T16:47:22.811405Z",
     "iopub.status.idle": "2026-12-28T16:47:22.839150Z",
     "shell.execute_reply.started": "2026-12-28T16:47:22.811377Z",
     "shell.execute_reply": "2026-12-28T16:47:22.838373Z"
    }
   },
   "outputs": [],
   "execution_count": 7
  },
  {
   "cell_type": "code",
   "source": "df.describe()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:47:34.368367Z",
     "iopub.execute_input": "2026-12-28T16:47:34.368674Z",
     "iopub.status.idle": "2026-12-28T16:47:34.399499Z",
     "shell.execute_reply.started": "2026-12-28T16:47:34.368652Z",
     "shell.execute_reply": "2026-12-28T16:47:34.398573Z"
    }
   },
   "outputs": [
    {
     "execution_count": 8,
     "output_type": "execute_result",
     "data": {
      "text/plain": "       Restaurant_latitude  Restaurant_longitude  Delivery_location_latitude  \\\ncount         41522.000000          41522.000000                41522.000000   \nmean             18.896960             76.914307                   18.960623   \nstd               5.461033              3.493224                    5.462841   \nmin               9.957144             72.768726                    9.967144   \n25%              12.986047             73.897902                   13.065662   \n50%              19.060834             76.618203                   19.115838   \n75%              22.751234             78.368855                   22.818060   \nmax              30.914057             88.433452                   31.054057   \n\n       Delivery_location_longitude  Vehicle_condition  \ncount                 41522.000000       41522.000000  \nmean                     76.977970           1.016281  \nstd                       3.493405           0.832827  \nmin                      72.778726           0.000000  \n25%                      73.939315           0.000000  \n50%                      76.663067           1.000000  \n75%                      78.403391           2.000000  \nmax                      88.563452           3.000000  ",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>Restaurant_latitude</th>\n      <th>Restaurant_longitude</th>\n      <th>Delivery_location_latitude</th>\n      <th>Delivery_location_longitude</th>\n      <th>Vehicle_condition</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>count</th>\n      <td>41522.000000</td>\n      <td>41522.000000</td>\n      <td>41522.000000</td>\n      <td>41522.000000</td>\n      <td>41522.000000</td>\n    </tr>\n    <tr>\n      <th>mean</th>\n      <td>18.896960</td>\n      <td>76.914307</td>\n      <td>18.960623</td>\n      <td>76.977970</td>\n      <td>1.016281</td>\n    </tr>\n    <tr>\n      <th>std</th>\n      <td>5.461033</td>\n      <td>3.493224</td>\n      <td>5.462841</td>\n      <td>3.493405</td>\n      <td>0.832827</td>\n    </tr>\n    <tr>\n      <th>min</th>\n      <td>9.957144</td>\n      <td>72.768726</td>\n      <td>9.967144</td>\n      <td>72.778726</td>\n      <td>0.000000</td>\n    </tr>\n    <tr>\n      <th>25%</th>\n      <td>12.986047</td>\n      <td>73.897902</td>\n      <td>13.065662</td>\n      <td>73.939315</td>\n      <td>0.000000</td>\n    </tr>\n    <tr>\n      <th>50%</th>\n      <td>19.060834</td>\n      <td>76.618203</td>\n      <td>19.115838</td>\n      <td>76.663067</td>\n      <td>1.000000</td>\n    </tr>\n    <tr>\n      <th>75%</th>\n      <td>22.751234</td>\n      <td>78.368855</td>\n      <td>22.818060</td>\n      <td>78.403391</td>\n      <td>2.000000</td>\n    </tr>\n    <tr>\n      <th>max</th>\n      <td>30.914057</td>\n      <td>88.433452</td>\n      <td>31.054057</td>\n      <td>88.563452</td>\n      <td>3.000000</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 8
  },
  {
   "cell_type": "code",
   "source": "df.head()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:48:12.556198Z",
     "iopub.execute_input": "2026-12-28T16:48:12.556588Z",
     "iopub.status.idle": "2026-12-28T16:48:12.575253Z",
     "shell.execute_reply.started": "2026-12-28T16:48:12.556562Z",
     "shell.execute_reply": "2026-12-28T16:48:12.574338Z"
    }
   },
   "outputs": [
    {
     "execution_count": 9,
     "output_type": "execute_result",
     "data": {
      "text/plain": "        ID Delivery_person_ID Delivery_person_Age Delivery_person_Ratings  \\\n0  0x4607     INDORES13DEL02                   37                     4.9   \n1  0xb379     BANGRES18DEL02                   34                     4.5   \n2  0x5d6d     BANGRES19DEL01                   23                     4.4   \n3  0x7a6a    COIMBRES13DEL02                   38                     4.7   \n4  0x70a2     CHENRES12DEL01                   32                     4.6   \n\n   Restaurant_latitude  Restaurant_longitude  Delivery_location_latitude  \\\n0            22.745049             75.892471                   22.765049   \n1            12.913041             77.683237                   13.043041   \n2            12.914264             77.678400                   12.924264   \n3            11.003669             76.976494                   11.053669   \n4            12.972793             80.249982                   13.012793   \n\n   Delivery_location_longitude  Order_Date Time_Orderd Time_Order_picked  \\\n0                    75.912471  19-03-2022    11:30:00          11:45:00   \n1                    77.813237  25-03-2022    19:45:00          19:50:00   \n2                    77.688400  19-03-2022    08:30:00          08:45:00   \n3                    77.026494  05-04-2022    18:00:00          18:10:00   \n4                    80.289982  26-03-2022    13:30:00          13:45:00   \n\n       Weatherconditions Road_traffic_density  Vehicle_condition  \\\n0       conditions Sunny                High                   2   \n1      conditions Stormy                 Jam                   2   \n2  conditions Sandstorms                 Low                   0   \n3       conditions Sunny              Medium                   0   \n4      conditions Cloudy                High                   1   \n\n  Type_of_order Type_of_vehicle multiple_deliveries Festival            City  \\\n0        Snack      motorcycle                    0      No           Urban    \n1        Snack         scooter                    1      No   Metropolitian    \n2       Drinks      motorcycle                    1      No           Urban    \n3       Buffet      motorcycle                    1      No   Metropolitian    \n4        Snack         scooter                    1      No   Metropolitian    \n\n  Time_taken(min)  \n0        (min) 24  \n1        (min) 33  \n2        (min) 26  \n3        (min) 21  \n4        (min) 30  ",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>ID</th>\n      <th>Delivery_person_ID</th>\n      <th>Delivery_person_Age</th>\n      <th>Delivery_person_Ratings</th>\n      <th>Restaurant_latitude</th>\n      <th>Restaurant_longitude</th>\n      <th>Delivery_location_latitude</th>\n      <th>Delivery_location_longitude</th>\n      <th>Order_Date</th>\n      <th>Time_Orderd</th>\n      <th>Time_Order_picked</th>\n      <th>Weatherconditions</th>\n      <th>Road_traffic_density</th>\n      <th>Vehicle_condition</th>\n      <th>Type_of_order</th>\n      <th>Type_of_vehicle</th>\n      <th>multiple_deliveries</th>\n      <th>Festival</th>\n      <th>City</th>\n      <th>Time_taken(min)</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>0</th>\n      <td>0x4607</td>\n      <td>INDORES13DEL02</td>\n      <td>37</td>\n      <td>4.9</td>\n      <td>22.745049</td>\n      <td>75.892471</td>\n      <td>22.765049</td>\n      <td>75.912471</td>\n      <td>19-03-2022</td>\n      <td>11:30:00</td>\n      <td>11:45:00</td>\n      <td>conditions Sunny</td>\n      <td>High</td>\n      <td>2</td>\n      <td>Snack</td>\n      <td>motorcycle</td>\n      <td>0</td>\n      <td>No</td>\n      <td>Urban</td>\n      <td>(min) 24</td>\n    </tr>\n    <tr>\n      <th>1</th>\n      <td>0xb379</td>\n      <td>BANGRES18DEL02</td>\n      <td>34</td>\n      <td>4.5</td>\n      <td>12.913041</td>\n      <td>77.683237</td>\n      <td>13.043041</td>\n      <td>77.813237</td>\n      <td>25-03-2022</td>\n      <td>19:45:00</td>\n      <td>19:50:00</td>\n      <td>conditions Stormy</td>\n      <td>Jam</td>\n      <td>2</td>\n      <td>Snack</td>\n      <td>scooter</td>\n      <td>1</td>\n      <td>No</td>\n      <td>Metropolitian</td>\n      <td>(min) 33</td>\n    </tr>\n    <tr>\n      <th>2</th>\n      <td>0x5d6d</td>\n      <td>BANGRES19DEL01</td>\n      <td>23</td>\n      <td>4.4</td>\n      <td>12.914264</td>\n      <td>77.678400</td>\n      <td>12.924264</td>\n      <td>77.688400</td>\n      <td>19-03-2022</td>\n      <td>08:30:00</td>\n      <td>08:45:00</td>\n      <td>conditions Sandstorms</td>\n      <td>Low</td>\n      <td>0</td>\n      <td>Drinks</td>\n      <td>motorcycle</td>\n      <td>1</td>\n      <td>No</td>\n      <td>Urban</td>\n      <td>(min) 26</td>\n    </tr>\n    <tr>\n      <th>3</th>\n      <td>0x7a6a</td>\n      <td>COIMBRES13DEL02</td>\n      <td>38</td>\n      <td>4.7</td>\n      <td>11.003669</td>\n      <td>76.976494</td>\n      <td>11.053669</td>\n      <td>77.026494</td>\n      <td>05-04-2022</td>\n      <td>18:00:00</td>\n      <td>18:10:00</td>\n      <td>conditions Sunny</td>\n      <td>Medium</td>\n      <td>0</td>\n      <td>Buffet</td>\n      <td>motorcycle</td>\n      <td>1</td>\n      <td>No</td>\n      <td>Metropolitian</td>\n      <td>(min) 21</td>\n    </tr>\n    <tr>\n      <th>4</th>\n      <td>0x70a2</td>\n      <td>CHENRES12DEL01</td>\n      <td>32</td>\n      <td>4.6</td>\n      <td>12.972793</td>\n      <td>80.249982</td>\n      <td>13.012793</td>\n      <td>80.289982</td>\n      <td>26-03-2022</td>\n      <td>13:30:00</td>\n      <td>13:45:00</td>\n      <td>conditions Cloudy</td>\n      <td>High</td>\n      <td>1</td>\n      <td>Snack</td>\n      <td>scooter</td>\n      <td>1</td>\n      <td>No</td>\n      <td>Metropolitian</td>\n      <td>(min) 30</td>\n    </tr>\n  </tbody>\n</table>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 9
  },
  {
   "cell_type": "code",
   "source": "df.info()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:50:00.145092Z",
     "iopub.execute_input": "2026-12-28T16:50:00.145494Z",
     "iopub.status.idle": "2026-12-28T16:50:00.218119Z",
     "shell.execute_reply.started": "2026-12-28T16:50:00.145468Z",
     "shell.execute_reply": "2026-12-28T16:50:00.217011Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "text": "<class 'pandas.core.frame.DataFrame'>\nIndex: 41522 entries, 0 to 45592\nData columns (total 20 columns):\n #   Column                       Non-Null Count  Dtype  \n---  ------                       --------------  -----  \n 0   ID                           41522 non-null  object \n 1   Delivery_person_ID           41522 non-null  object \n 2   Delivery_person_Age          41522 non-null  object \n 3   Delivery_person_Ratings      41522 non-null  object \n 4   Restaurant_latitude          41522 non-null  float64\n 5   Restaurant_longitude         41522 non-null  float64\n 6   Delivery_location_latitude   41522 non-null  float64\n 7   Delivery_location_longitude  41522 non-null  float64\n 8   Order_Date                   41522 non-null  object \n 9   Time_Orderd                  41522 non-null  object \n 10  Time_Order_picked            41522 non-null  object \n 11  Weatherconditions            41522 non-null  object \n 12  Road_traffic_density         41522 non-null  object \n 13  Vehicle_condition            41522 non-null  int64  \n 14  Type_of_order                41522 non-null  object \n 15  Type_of_vehicle              41522 non-null  object \n 16  multiple_deliveries          41522 non-null  object \n 17  Festival                     41522 non-null  object \n 18  City                         41522 non-null  object \n 19  Time_taken(min)              41522 non-null  object \ndtypes: float64(4), int64(1), object(15)\nmemory usage: 6.7+ MB\n",
     "output_type": "stream"
    }
   ],
   "execution_count": 10
  },
  {
   "cell_type": "code",
   "source": "df[\"Weatherconditions\"].value_counts()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:52:05.384494Z",
     "iopub.execute_input": "2026-12-28T16:52:05.384882Z",
     "iopub.status.idle": "2026-12-28T16:52:05.396368Z",
     "shell.execute_reply.started": "2026-12-28T16:52:05.384856Z",
     "shell.execute_reply": "2026-12-28T16:52:05.395351Z"
    }
   },
   "outputs": [
    {
     "execution_count": 11,
     "output_type": "execute_result",
     "data": {
      "text/plain": "Weatherconditions\nconditions Fog           6962\nconditions Stormy        6932\nconditions Cloudy        6881\nconditions Sandstorms    6853\nconditions Windy         6792\nconditions Sunny         6682\nconditions NaN            420\nName: count, dtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 11
  },
  {
   "cell_type": "code",
   "source": "df[\"Road_traffic_density\"].value_counts()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:52:33.398390Z",
     "iopub.execute_input": "2026-12-28T16:52:33.399171Z",
     "iopub.status.idle": "2026-12-28T16:52:33.410888Z",
     "shell.execute_reply.started": "2026-12-28T16:52:33.399135Z",
     "shell.execute_reply": "2026-12-28T16:52:33.409789Z"
    }
   },
   "outputs": [
    {
     "execution_count": 12,
     "output_type": "execute_result",
     "data": {
      "text/plain": "Road_traffic_density\nLow        14095\nJam        12950\nMedium     10023\nHigh        4046\nNaN          408\nName: count, dtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 12
  },
  {
   "cell_type": "code",
   "source": "df[\"Type_of_order\"].value_counts()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:52:54.960041Z",
     "iopub.execute_input": "2026-12-28T16:52:54.960350Z",
     "iopub.status.idle": "2026-12-28T16:52:54.970849Z",
     "shell.execute_reply.started": "2026-12-28T16:52:54.960327Z",
     "shell.execute_reply": "2026-12-28T16:52:54.969999Z"
    }
   },
   "outputs": [
    {
     "execution_count": 13,
     "output_type": "execute_result",
     "data": {
      "text/plain": "Type_of_order\nSnack      10511\nMeal       10398\nDrinks     10348\nBuffet     10265\nName: count, dtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 13
  },
  {
   "cell_type": "code",
   "source": "df[\"Type_of_vehicle\"].value_counts()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:53:57.371747Z",
     "iopub.execute_input": "2026-12-28T16:53:57.372820Z",
     "iopub.status.idle": "2026-12-28T16:53:57.383692Z",
     "shell.execute_reply.started": "2026-12-28T16:53:57.372784Z",
     "shell.execute_reply": "2026-12-28T16:53:57.382648Z"
    }
   },
   "outputs": [
    {
     "execution_count": 14,
     "output_type": "execute_result",
     "data": {
      "text/plain": "Type_of_vehicle\nmotorcycle           24197\nscooter              13878\nelectric_scooter      3404\nbicycle                 43\nName: count, dtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 14
  },
  {
   "cell_type": "code",
   "source": "df[\"City\"].value_counts()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:54:31.392355Z",
     "iopub.execute_input": "2026-12-28T16:54:31.392651Z",
     "iopub.status.idle": "2026-12-28T16:54:31.402750Z",
     "shell.execute_reply.started": "2026-12-28T16:54:31.392628Z",
     "shell.execute_reply": "2026-12-28T16:54:31.401869Z"
    }
   },
   "outputs": [
    {
     "execution_count": 15,
     "output_type": "execute_result",
     "data": {
      "text/plain": "City\nMetropolitian     31103\nUrban              9175\nNaN                1097\nSemi-Urban          147\nName: count, dtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 15
  },
  {
   "cell_type": "code",
   "source": "df[\"Time_taken(min)\"].value_counts()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T16:55:00.529549Z",
     "iopub.execute_input": "2026-12-28T16:55:00.529865Z",
     "iopub.status.idle": "2026-12-28T16:55:00.540698Z",
     "shell.execute_reply.started": "2026-12-28T16:55:00.529840Z",
     "shell.execute_reply": "2026-12-28T16:55:00.539734Z"
    }
   },
   "outputs": [
    {
     "execution_count": 16,
     "output_type": "execute_result",
     "data": {
      "text/plain": "Time_taken(min)\n(min) 26    1943\n(min) 25    1877\n(min) 27    1809\n(min) 28    1778\n(min) 29    1770\n(min) 19    1652\n(min) 15    1623\n(min) 18    1586\n(min) 16    1561\n(min) 17    1532\n(min) 24    1527\n(min) 23    1496\n(min) 20    1487\n(min) 22    1487\n(min) 21    1444\n(min) 33    1175\n(min) 30    1121\n(min) 31    1116\n(min) 34    1067\n(min) 32    1027\n(min) 38     814\n(min) 39     776\n(min) 36     767\n(min) 35     766\n(min) 37     743\n(min) 11     694\n(min) 10     685\n(min) 12     677\n(min) 14     669\n(min) 13     661\n(min) 43     517\n(min) 42     516\n(min) 40     514\n(min) 44     501\n(min) 41     501\n(min) 47     272\n(min) 49     254\n(min) 46     253\n(min) 48     252\n(min) 45     223\n(min) 53      89\n(min) 54      82\n(min) 51      80\n(min) 52      72\n(min) 50      66\nName: count, dtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 16
  },
  {
   "cell_type": "code",
   "source": "# 1. String halindeki 'NaN' değerlerini ve gereksiz boşlukları gerçek NaN'a çevir\ndf = df.replace(r'^\\s*(conditions\\s+)?NaN\\s*$', np.nan, regex=True)\n\n# 2. Ön ekleri temizle ve sayısal sütunları dönüştür\ndf['Time_taken(min)'] = df['Time_taken(min)'].str.replace('(min) ', '', regex=False).astype('int64')\ndf['Weatherconditions'] = df['Weatherconditions'].str.replace('conditions ', '', regex=False).str.strip()\ndf[['Delivery_person_Age', 'Delivery_person_Ratings', 'multiple_deliveries']] = df[['Delivery_person_Age', 'Delivery_person_Ratings', 'multiple_deliveries']].apply(pd.to_numeric)\n\n# 3. Sıralı kategorileri map ile dönüştür (boşlukları temizleyerek)\ndf['Road_traffic_density'] = df['Road_traffic_density'].str.strip().map({'Low': 0, 'Medium': 1, 'High': 2, 'Jam': 3})\ndf['City'] = df['City'].str.strip().map({'Semi-Urban': 0, 'Urban': 1, 'Metropolitian': 2})\n\n# 4. Sırasız kategorileri One-Hot Encoding (0/1) yap\ndf = pd.get_dummies(df, columns=['Weatherconditions', 'Type_of_order', 'Type_of_vehicle'], dtype='int64')\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:06:16.951924Z",
     "iopub.execute_input": "2026-12-28T17:06:16.952861Z",
     "iopub.status.idle": "2026-12-28T17:06:17.490850Z",
     "shell.execute_reply.started": "2026-12-28T17:06:16.952828Z",
     "shell.execute_reply": "2026-12-28T17:06:17.490067Z"
    }
   },
   "outputs": [],
   "execution_count": 17
  },
  {
   "cell_type": "code",
   "source": "df.head()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:06:26.094712Z",
     "iopub.execute_input": "2026-12-28T17:06:26.096022Z",
     "iopub.status.idle": "2026-12-28T17:06:26.114953Z",
     "shell.execute_reply.started": "2026-12-28T17:06:26.095987Z",
     "shell.execute_reply": "2026-12-28T17:06:26.114206Z"
    }
   },
   "outputs": [
    {
     "execution_count": 18,
     "output_type": "execute_result",
     "data": {
      "text/plain": "        ID Delivery_person_ID  Delivery_person_Age  Delivery_person_Ratings  \\\n0  0x4607     INDORES13DEL02                  37.0                      4.9   \n1  0xb379     BANGRES18DEL02                  34.0                      4.5   \n2  0x5d6d     BANGRES19DEL01                  23.0                      4.4   \n3  0x7a6a    COIMBRES13DEL02                  38.0                      4.7   \n4  0x70a2     CHENRES12DEL01                  32.0                      4.6   \n\n   Restaurant_latitude  Restaurant_longitude  Delivery_location_latitude  \\\n0            22.745049             75.892471                   22.765049   \n1            12.913041             77.683237                   13.043041   \n2            12.914264             77.678400                   12.924264   \n3            11.003669             76.976494                   11.053669   \n4            12.972793             80.249982                   13.012793   \n\n   Delivery_location_longitude  Order_Date Time_Orderd  ...  \\\n0                    75.912471  19-03-2022    11:30:00  ...   \n1                    77.813237  25-03-2022    19:45:00  ...   \n2                    77.688400  19-03-2022    08:30:00  ...   \n3                    77.026494  05-04-2022    18:00:00  ...   \n4                    80.289982  26-03-2022    13:30:00  ...   \n\n  Weatherconditions_Sunny  Weatherconditions_Windy  Type_of_order_Buffet   \\\n0                       1                        0                      0   \n1                       0                        0                      0   \n2                       0                        0                      0   \n3                       1                        0                      1   \n4                       0                        0                      0   \n\n   Type_of_order_Drinks  Type_of_order_Meal   Type_of_order_Snack   \\\n0                      0                   0                     1   \n1                      0                   0                     1   \n2                      1                   0                     0   \n3                      0                   0                     0   \n4                      0                   0                     1   \n\n   Type_of_vehicle_bicycle   Type_of_vehicle_electric_scooter   \\\n0                         0                                  0   \n1                         0                                  0   \n2                         0                                  0   \n3                         0                                  0   \n4                         0                                  0   \n\n   Type_of_vehicle_motorcycle   Type_of_vehicle_scooter   \n0                            1                         0  \n1                            0                         1  \n2                            1                         0  \n3                            1                         0  \n4                            0                         1  \n\n[5 rows x 31 columns]",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>ID</th>\n      <th>Delivery_person_ID</th>\n      <th>Delivery_person_Age</th>\n      <th>Delivery_person_Ratings</th>\n      <th>Restaurant_latitude</th>\n      <th>Restaurant_longitude</th>\n      <th>Delivery_location_latitude</th>\n      <th>Delivery_location_longitude</th>\n      <th>Order_Date</th>\n      <th>Time_Orderd</th>\n      <th>...</th>\n      <th>Weatherconditions_Sunny</th>\n      <th>Weatherconditions_Windy</th>\n      <th>Type_of_order_Buffet</th>\n      <th>Type_of_order_Drinks</th>\n      <th>Type_of_order_Meal</th>\n      <th>Type_of_order_Snack</th>\n      <th>Type_of_vehicle_bicycle</th>\n      <th>Type_of_vehicle_electric_scooter</th>\n      <th>Type_of_vehicle_motorcycle</th>\n      <th>Type_of_vehicle_scooter</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>0</th>\n      <td>0x4607</td>\n      <td>INDORES13DEL02</td>\n      <td>37.0</td>\n      <td>4.9</td>\n      <td>22.745049</td>\n      <td>75.892471</td>\n      <td>22.765049</td>\n      <td>75.912471</td>\n      <td>19-03-2022</td>\n      <td>11:30:00</td>\n      <td>...</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>1</th>\n      <td>0xb379</td>\n      <td>BANGRES18DEL02</td>\n      <td>34.0</td>\n      <td>4.5</td>\n      <td>12.913041</td>\n      <td>77.683237</td>\n      <td>13.043041</td>\n      <td>77.813237</td>\n      <td>25-03-2022</td>\n      <td>19:45:00</td>\n      <td>...</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n    </tr>\n    <tr>\n      <th>2</th>\n      <td>0x5d6d</td>\n      <td>BANGRES19DEL01</td>\n      <td>23.0</td>\n      <td>4.4</td>\n      <td>12.914264</td>\n      <td>77.678400</td>\n      <td>12.924264</td>\n      <td>77.688400</td>\n      <td>19-03-2022</td>\n      <td>08:30:00</td>\n      <td>...</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>3</th>\n      <td>0x7a6a</td>\n      <td>COIMBRES13DEL02</td>\n      <td>38.0</td>\n      <td>4.7</td>\n      <td>11.003669</td>\n      <td>76.976494</td>\n      <td>11.053669</td>\n      <td>77.026494</td>\n      <td>05-04-2022</td>\n      <td>18:00:00</td>\n      <td>...</td>\n      <td>1</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>4</th>\n      <td>0x70a2</td>\n      <td>CHENRES12DEL01</td>\n      <td>32.0</td>\n      <td>4.6</td>\n      <td>12.972793</td>\n      <td>80.249982</td>\n      <td>13.012793</td>\n      <td>80.289982</td>\n      <td>26-03-2022</td>\n      <td>13:30:00</td>\n      <td>...</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n    </tr>\n  </tbody>\n</table>\n<p>5 rows × 31 columns</p>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 18
  },
  {
   "cell_type": "code",
   "source": "df.info()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:10:28.121635Z",
     "iopub.execute_input": "2026-12-28T17:10:28.122608Z",
     "iopub.status.idle": "2026-12-28T17:10:28.149412Z",
     "shell.execute_reply.started": "2026-12-28T17:10:28.122578Z",
     "shell.execute_reply": "2026-12-28T17:10:28.148419Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "text": "<class 'pandas.core.frame.DataFrame'>\nIndex: 41522 entries, 0 to 45592\nData columns (total 31 columns):\n #   Column                             Non-Null Count  Dtype  \n---  ------                             --------------  -----  \n 0   ID                                 41522 non-null  object \n 1   Delivery_person_ID                 41522 non-null  object \n 2   Delivery_person_Age                40046 non-null  float64\n 3   Delivery_person_Ratings            40007 non-null  float64\n 4   Restaurant_latitude                41522 non-null  float64\n 5   Restaurant_longitude               41522 non-null  float64\n 6   Delivery_location_latitude         41522 non-null  float64\n 7   Delivery_location_longitude        41522 non-null  float64\n 8   Order_Date                         41522 non-null  object \n 9   Time_Orderd                        40197 non-null  object \n 10  Time_Order_picked                  41522 non-null  object \n 11  Road_traffic_density               41114 non-null  float64\n 12  Vehicle_condition                  41522 non-null  int64  \n 13  multiple_deliveries                40625 non-null  float64\n 14  Festival                           41307 non-null  object \n 15  City                               40425 non-null  float64\n 16  Time_taken(min)                    41522 non-null  int64  \n 17  Weatherconditions_Cloudy           41522 non-null  int64  \n 18  Weatherconditions_Fog              41522 non-null  int64  \n 19  Weatherconditions_Sandstorms       41522 non-null  int64  \n 20  Weatherconditions_Stormy           41522 non-null  int64  \n 21  Weatherconditions_Sunny            41522 non-null  int64  \n 22  Weatherconditions_Windy            41522 non-null  int64  \n 23  Type_of_order_Buffet               41522 non-null  int64  \n 24  Type_of_order_Drinks               41522 non-null  int64  \n 25  Type_of_order_Meal                 41522 non-null  int64  \n 26  Type_of_order_Snack                41522 non-null  int64  \n 27  Type_of_vehicle_bicycle            41522 non-null  int64  \n 28  Type_of_vehicle_electric_scooter   41522 non-null  int64  \n 29  Type_of_vehicle_motorcycle         41522 non-null  int64  \n 30  Type_of_vehicle_scooter            41522 non-null  int64  \ndtypes: float64(9), int64(16), object(6)\nmemory usage: 10.1+ MB\n",
     "output_type": "stream"
    }
   ],
   "execution_count": 20
  },
  {
   "cell_type": "code",
   "source": "df[\"Festival\"].value_counts()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:18:40.476479Z",
     "iopub.execute_input": "2026-12-28T17:18:40.477646Z",
     "iopub.status.idle": "2026-12-28T17:18:40.487901Z",
     "shell.execute_reply.started": "2026-12-28T17:18:40.477613Z",
     "shell.execute_reply": "2026-12-28T17:18:40.487032Z"
    }
   },
   "outputs": [
    {
     "execution_count": 22,
     "output_type": "execute_result",
     "data": {
      "text/plain": "Festival\nNo      40495\nYes       812\nName: count, dtype: int64"
     },
     "metadata": {}
    }
   ],
   "execution_count": 22
  },
  {
   "cell_type": "code",
   "source": "df['Festival'] = df['Festival'].str.strip().map({'No': 0, 'Yes': 1})\ndf = df.drop(['Order_Date', 'Time_Orderd', 'Time_Order_picked'], axis=1)\ndf.dropna(inplace=True)\ndf['Festival'] = df['Festival'].astype('int64')",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:20:37.873555Z",
     "iopub.execute_input": "2026-12-28T17:20:37.873851Z",
     "iopub.status.idle": "2026-12-28T17:20:37.912886Z",
     "shell.execute_reply.started": "2026-12-28T17:20:37.873826Z",
     "shell.execute_reply": "2026-12-28T17:20:37.911988Z"
    }
   },
   "outputs": [],
   "execution_count": 23
  },
  {
   "cell_type": "code",
   "source": "df.head()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:20:47.719508Z",
     "iopub.execute_input": "2026-12-28T17:20:47.719792Z",
     "iopub.status.idle": "2026-12-28T17:20:47.739699Z",
     "shell.execute_reply.started": "2026-12-28T17:20:47.719770Z",
     "shell.execute_reply": "2026-12-28T17:20:47.738541Z"
    }
   },
   "outputs": [
    {
     "execution_count": 24,
     "output_type": "execute_result",
     "data": {
      "text/plain": "        ID Delivery_person_ID  Delivery_person_Age  Delivery_person_Ratings  \\\n0  0x4607     INDORES13DEL02                  37.0                      4.9   \n1  0xb379     BANGRES18DEL02                  34.0                      4.5   \n2  0x5d6d     BANGRES19DEL01                  23.0                      4.4   \n3  0x7a6a    COIMBRES13DEL02                  38.0                      4.7   \n4  0x70a2     CHENRES12DEL01                  32.0                      4.6   \n\n   Restaurant_latitude  Restaurant_longitude  Delivery_location_latitude  \\\n0            22.745049             75.892471                   22.765049   \n1            12.913041             77.683237                   13.043041   \n2            12.914264             77.678400                   12.924264   \n3            11.003669             76.976494                   11.053669   \n4            12.972793             80.249982                   13.012793   \n\n   Delivery_location_longitude  Road_traffic_density  Vehicle_condition  ...  \\\n0                    75.912471                   2.0                  2  ...   \n1                    77.813237                   3.0                  2  ...   \n2                    77.688400                   0.0                  0  ...   \n3                    77.026494                   1.0                  0  ...   \n4                    80.289982                   2.0                  1  ...   \n\n   Weatherconditions_Sunny  Weatherconditions_Windy  Type_of_order_Buffet   \\\n0                        1                        0                      0   \n1                        0                        0                      0   \n2                        0                        0                      0   \n3                        1                        0                      1   \n4                        0                        0                      0   \n\n   Type_of_order_Drinks   Type_of_order_Meal   Type_of_order_Snack   \\\n0                      0                    0                     1   \n1                      0                    0                     1   \n2                      1                    0                     0   \n3                      0                    0                     0   \n4                      0                    0                     1   \n\n   Type_of_vehicle_bicycle   Type_of_vehicle_electric_scooter   \\\n0                         0                                  0   \n1                         0                                  0   \n2                         0                                  0   \n3                         0                                  0   \n4                         0                                  0   \n\n   Type_of_vehicle_motorcycle   Type_of_vehicle_scooter   \n0                            1                         0  \n1                            0                         1  \n2                            1                         0  \n3                            1                         0  \n4                            0                         1  \n\n[5 rows x 28 columns]",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>ID</th>\n      <th>Delivery_person_ID</th>\n      <th>Delivery_person_Age</th>\n      <th>Delivery_person_Ratings</th>\n      <th>Restaurant_latitude</th>\n      <th>Restaurant_longitude</th>\n      <th>Delivery_location_latitude</th>\n      <th>Delivery_location_longitude</th>\n      <th>Road_traffic_density</th>\n      <th>Vehicle_condition</th>\n      <th>...</th>\n      <th>Weatherconditions_Sunny</th>\n      <th>Weatherconditions_Windy</th>\n      <th>Type_of_order_Buffet</th>\n      <th>Type_of_order_Drinks</th>\n      <th>Type_of_order_Meal</th>\n      <th>Type_of_order_Snack</th>\n      <th>Type_of_vehicle_bicycle</th>\n      <th>Type_of_vehicle_electric_scooter</th>\n      <th>Type_of_vehicle_motorcycle</th>\n      <th>Type_of_vehicle_scooter</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>0</th>\n      <td>0x4607</td>\n      <td>INDORES13DEL02</td>\n      <td>37.0</td>\n      <td>4.9</td>\n      <td>22.745049</td>\n      <td>75.892471</td>\n      <td>22.765049</td>\n      <td>75.912471</td>\n      <td>2.0</td>\n      <td>2</td>\n      <td>...</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>1</th>\n      <td>0xb379</td>\n      <td>BANGRES18DEL02</td>\n      <td>34.0</td>\n      <td>4.5</td>\n      <td>12.913041</td>\n      <td>77.683237</td>\n      <td>13.043041</td>\n      <td>77.813237</td>\n      <td>3.0</td>\n      <td>2</td>\n      <td>...</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n    </tr>\n    <tr>\n      <th>2</th>\n      <td>0x5d6d</td>\n      <td>BANGRES19DEL01</td>\n      <td>23.0</td>\n      <td>4.4</td>\n      <td>12.914264</td>\n      <td>77.678400</td>\n      <td>12.924264</td>\n      <td>77.688400</td>\n      <td>0.0</td>\n      <td>0</td>\n      <td>...</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>3</th>\n      <td>0x7a6a</td>\n      <td>COIMBRES13DEL02</td>\n      <td>38.0</td>\n      <td>4.7</td>\n      <td>11.003669</td>\n      <td>76.976494</td>\n      <td>11.053669</td>\n      <td>77.026494</td>\n      <td>1.0</td>\n      <td>0</td>\n      <td>...</td>\n      <td>1</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>4</th>\n      <td>0x70a2</td>\n      <td>CHENRES12DEL01</td>\n      <td>32.0</td>\n      <td>4.6</td>\n      <td>12.972793</td>\n      <td>80.249982</td>\n      <td>13.012793</td>\n      <td>80.289982</td>\n      <td>2.0</td>\n      <td>1</td>\n      <td>...</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n    </tr>\n  </tbody>\n</table>\n<p>5 rows × 28 columns</p>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 24
  },
  {
   "cell_type": "code",
   "source": "df = df.drop(['ID', 'Delivery_person_ID'], axis=1)\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:20:59.294136Z",
     "iopub.execute_input": "2026-12-28T17:20:59.295215Z",
     "iopub.status.idle": "2026-12-28T17:20:59.301505Z",
     "shell.execute_reply.started": "2026-12-28T17:20:59.295183Z",
     "shell.execute_reply": "2026-12-28T17:20:59.300815Z"
    }
   },
   "outputs": [],
   "execution_count": 25
  },
  {
   "cell_type": "code",
   "source": "df.head()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:21:08.010395Z",
     "iopub.execute_input": "2026-12-28T17:21:08.011214Z",
     "iopub.status.idle": "2026-12-28T17:21:08.030603Z",
     "shell.execute_reply.started": "2026-12-28T17:21:08.011182Z",
     "shell.execute_reply": "2026-12-28T17:21:08.029738Z"
    }
   },
   "outputs": [
    {
     "execution_count": 26,
     "output_type": "execute_result",
     "data": {
      "text/plain": "   Delivery_person_Age  Delivery_person_Ratings  Restaurant_latitude  \\\n0                 37.0                      4.9            22.745049   \n1                 34.0                      4.5            12.913041   \n2                 23.0                      4.4            12.914264   \n3                 38.0                      4.7            11.003669   \n4                 32.0                      4.6            12.972793   \n\n   Restaurant_longitude  Delivery_location_latitude  \\\n0             75.892471                   22.765049   \n1             77.683237                   13.043041   \n2             77.678400                   12.924264   \n3             76.976494                   11.053669   \n4             80.249982                   13.012793   \n\n   Delivery_location_longitude  Road_traffic_density  Vehicle_condition  \\\n0                    75.912471                   2.0                  2   \n1                    77.813237                   3.0                  2   \n2                    77.688400                   0.0                  0   \n3                    77.026494                   1.0                  0   \n4                    80.289982                   2.0                  1   \n\n   multiple_deliveries  Festival  ...  Weatherconditions_Sunny  \\\n0                  0.0         0  ...                        1   \n1                  1.0         0  ...                        0   \n2                  1.0         0  ...                        0   \n3                  1.0         0  ...                        1   \n4                  1.0         0  ...                        0   \n\n   Weatherconditions_Windy  Type_of_order_Buffet   Type_of_order_Drinks   \\\n0                        0                      0                      0   \n1                        0                      0                      0   \n2                        0                      0                      1   \n3                        0                      1                      0   \n4                        0                      0                      0   \n\n   Type_of_order_Meal   Type_of_order_Snack   Type_of_vehicle_bicycle   \\\n0                    0                     1                         0   \n1                    0                     1                         0   \n2                    0                     0                         0   \n3                    0                     0                         0   \n4                    0                     1                         0   \n\n   Type_of_vehicle_electric_scooter   Type_of_vehicle_motorcycle   \\\n0                                  0                            1   \n1                                  0                            0   \n2                                  0                            1   \n3                                  0                            1   \n4                                  0                            0   \n\n   Type_of_vehicle_scooter   \n0                         0  \n1                         1  \n2                         0  \n3                         0  \n4                         1  \n\n[5 rows x 26 columns]",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>Delivery_person_Age</th>\n      <th>Delivery_person_Ratings</th>\n      <th>Restaurant_latitude</th>\n      <th>Restaurant_longitude</th>\n      <th>Delivery_location_latitude</th>\n      <th>Delivery_location_longitude</th>\n      <th>Road_traffic_density</th>\n      <th>Vehicle_condition</th>\n      <th>multiple_deliveries</th>\n      <th>Festival</th>\n      <th>...</th>\n      <th>Weatherconditions_Sunny</th>\n      <th>Weatherconditions_Windy</th>\n      <th>Type_of_order_Buffet</th>\n      <th>Type_of_order_Drinks</th>\n      <th>Type_of_order_Meal</th>\n      <th>Type_of_order_Snack</th>\n      <th>Type_of_vehicle_bicycle</th>\n      <th>Type_of_vehicle_electric_scooter</th>\n      <th>Type_of_vehicle_motorcycle</th>\n      <th>Type_of_vehicle_scooter</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>0</th>\n      <td>37.0</td>\n      <td>4.9</td>\n      <td>22.745049</td>\n      <td>75.892471</td>\n      <td>22.765049</td>\n      <td>75.912471</td>\n      <td>2.0</td>\n      <td>2</td>\n      <td>0.0</td>\n      <td>0</td>\n      <td>...</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>1</th>\n      <td>34.0</td>\n      <td>4.5</td>\n      <td>12.913041</td>\n      <td>77.683237</td>\n      <td>13.043041</td>\n      <td>77.813237</td>\n      <td>3.0</td>\n      <td>2</td>\n      <td>1.0</td>\n      <td>0</td>\n      <td>...</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n    </tr>\n    <tr>\n      <th>2</th>\n      <td>23.0</td>\n      <td>4.4</td>\n      <td>12.914264</td>\n      <td>77.678400</td>\n      <td>12.924264</td>\n      <td>77.688400</td>\n      <td>0.0</td>\n      <td>0</td>\n      <td>1.0</td>\n      <td>0</td>\n      <td>...</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>3</th>\n      <td>38.0</td>\n      <td>4.7</td>\n      <td>11.003669</td>\n      <td>76.976494</td>\n      <td>11.053669</td>\n      <td>77.026494</td>\n      <td>1.0</td>\n      <td>0</td>\n      <td>1.0</td>\n      <td>0</td>\n      <td>...</td>\n      <td>1</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>4</th>\n      <td>32.0</td>\n      <td>4.6</td>\n      <td>12.972793</td>\n      <td>80.249982</td>\n      <td>13.012793</td>\n      <td>80.289982</td>\n      <td>2.0</td>\n      <td>1</td>\n      <td>1.0</td>\n      <td>0</td>\n      <td>...</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n      <td>0</td>\n      <td>0</td>\n      <td>0</td>\n      <td>1</td>\n    </tr>\n  </tbody>\n</table>\n<p>5 rows × 26 columns</p>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 26
  },
  {
   "cell_type": "code",
   "source": "df.info()",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:21:21.440896Z",
     "iopub.execute_input": "2026-12-28T17:21:21.441745Z",
     "iopub.status.idle": "2026-12-28T17:21:21.453981Z",
     "shell.execute_reply.started": "2026-12-28T17:21:21.441715Z",
     "shell.execute_reply": "2026-12-28T17:21:21.453333Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "text": "<class 'pandas.core.frame.DataFrame'>\nIndex: 37918 entries, 0 to 45592\nData columns (total 26 columns):\n #   Column                             Non-Null Count  Dtype  \n---  ------                             --------------  -----  \n 0   Delivery_person_Age                37918 non-null  float64\n 1   Delivery_person_Ratings            37918 non-null  float64\n 2   Restaurant_latitude                37918 non-null  float64\n 3   Restaurant_longitude               37918 non-null  float64\n 4   Delivery_location_latitude         37918 non-null  float64\n 5   Delivery_location_longitude        37918 non-null  float64\n 6   Road_traffic_density               37918 non-null  float64\n 7   Vehicle_condition                  37918 non-null  int64  \n 8   multiple_deliveries                37918 non-null  float64\n 9   Festival                           37918 non-null  int64  \n 10  City                               37918 non-null  float64\n 11  Time_taken(min)                    37918 non-null  int64  \n 12  Weatherconditions_Cloudy           37918 non-null  int64  \n 13  Weatherconditions_Fog              37918 non-null  int64  \n 14  Weatherconditions_Sandstorms       37918 non-null  int64  \n 15  Weatherconditions_Stormy           37918 non-null  int64  \n 16  Weatherconditions_Sunny            37918 non-null  int64  \n 17  Weatherconditions_Windy            37918 non-null  int64  \n 18  Type_of_order_Buffet               37918 non-null  int64  \n 19  Type_of_order_Drinks               37918 non-null  int64  \n 20  Type_of_order_Meal                 37918 non-null  int64  \n 21  Type_of_order_Snack                37918 non-null  int64  \n 22  Type_of_vehicle_bicycle            37918 non-null  int64  \n 23  Type_of_vehicle_electric_scooter   37918 non-null  int64  \n 24  Type_of_vehicle_motorcycle         37918 non-null  int64  \n 25  Type_of_vehicle_scooter            37918 non-null  int64  \ndtypes: float64(9), int64(17)\nmemory usage: 7.8 MB\n",
     "output_type": "stream"
    }
   ],
   "execution_count": 27
  },
  {
   "cell_type": "code",
   "source": "from sklearn.cluster import KMeans\nfrom sklearn.metrics import silhouette_score",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:40:09.011853Z",
     "iopub.execute_input": "2026-12-28T17:40:09.012777Z",
     "iopub.status.idle": "2026-12-28T17:40:10.371035Z",
     "shell.execute_reply.started": "2026-12-28T17:40:09.012743Z",
     "shell.execute_reply": "2026-12-28T17:40:10.370116Z"
    }
   },
   "outputs": [],
   "execution_count": 28
  },
  {
   "cell_type": "code",
   "source": "from sklearn.preprocessing import StandardScaler\nx = StandardScaler().fit_transform(df)",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:40:40.274000Z",
     "iopub.execute_input": "2026-12-28T17:40:40.274955Z",
     "iopub.status.idle": "2026-12-28T17:40:40.310148Z",
     "shell.execute_reply.started": "2026-12-28T17:40:40.274922Z",
     "shell.execute_reply": "2026-12-28T17:40:40.309348Z"
    }
   },
   "outputs": [],
   "execution_count": 30
  },
  {
   "cell_type": "code",
   "source": "x = df\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:40:49.216317Z",
     "iopub.execute_input": "2026-12-28T17:40:49.217218Z",
     "iopub.status.idle": "2026-12-28T17:40:49.222115Z",
     "shell.execute_reply.started": "2026-12-28T17:40:49.217186Z",
     "shell.execute_reply": "2026-12-28T17:40:49.221094Z"
    }
   },
   "outputs": [],
   "execution_count": 31
  },
  {
   "cell_type": "code",
   "source": "model=KMeans(3)\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:40:59.158800Z",
     "iopub.execute_input": "2026-12-28T17:40:59.159441Z",
     "iopub.status.idle": "2026-12-28T17:40:59.163870Z",
     "shell.execute_reply.started": "2026-12-28T17:40:59.159408Z",
     "shell.execute_reply": "2026-12-28T17:40:59.162737Z"
    }
   },
   "outputs": [],
   "execution_count": 32
  },
  {
   "cell_type": "code",
   "source": "model=model.fit(x)\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:41:07.226700Z",
     "iopub.execute_input": "2026-12-28T17:41:07.227113Z",
     "iopub.status.idle": "2026-12-28T17:41:07.449244Z",
     "shell.execute_reply.started": "2026-12-28T17:41:07.227084Z",
     "shell.execute_reply": "2026-12-28T17:41:07.448382Z"
    }
   },
   "outputs": [],
   "execution_count": 33
  },
  {
   "cell_type": "code",
   "source": "tahmin=model.predict(x)\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:41:15.777622Z",
     "iopub.execute_input": "2026-12-28T17:41:15.778582Z",
     "iopub.status.idle": "2026-12-28T17:41:15.797508Z",
     "shell.execute_reply.started": "2026-12-28T17:41:15.778549Z",
     "shell.execute_reply": "2026-12-28T17:41:15.796624Z"
    }
   },
   "outputs": [],
   "execution_count": 34
  },
  {
   "cell_type": "code",
   "source": "x['cluster']=tahmin\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:41:24.371324Z",
     "iopub.execute_input": "2026-12-28T17:41:24.371627Z",
     "iopub.status.idle": "2026-12-28T17:41:24.377012Z",
     "shell.execute_reply.started": "2026-12-28T17:41:24.371603Z",
     "shell.execute_reply": "2026-12-28T17:41:24.375914Z"
    }
   },
   "outputs": [],
   "execution_count": 35
  },
  {
   "cell_type": "code",
   "source": "import seaborn as sns\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:43:06.498830Z",
     "iopub.execute_input": "2026-12-28T17:43:06.499890Z",
     "iopub.status.idle": "2026-12-28T17:43:06.893233Z",
     "shell.execute_reply.started": "2026-12-28T17:43:06.499848Z",
     "shell.execute_reply": "2026-12-28T17:43:06.892169Z"
    }
   },
   "outputs": [],
   "execution_count": 36
  },
  {
   "cell_type": "code",
   "source": "silhouette_score(x, tahmin)\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:43:09.187148Z",
     "iopub.execute_input": "2026-12-28T17:43:09.187537Z",
     "iopub.status.idle": "2026-12-28T17:43:27.065730Z",
     "shell.execute_reply.started": "2026-12-28T17:43:09.187509Z",
     "shell.execute_reply": "2026-12-28T17:43:27.064901Z"
    }
   },
   "outputs": [
    {
     "execution_count": 37,
     "output_type": "execute_result",
     "data": {
      "text/plain": "np.float64(0.2494153771538332)"
     },
     "metadata": {}
    }
   ],
   "execution_count": 37
  },
  {
   "cell_type": "code",
   "source": "#wcss= within cluster sum of squares\nwcss=[]\nss=[]\nfor i in range(2,10):\n    model=KMeans(i)\n    model=model.fit(x)\n    tahmin=model.predict(x)\n    ss1=silhouette_score(x,tahmin)\n    ss.append(ss1)\n    print(ss1)\n    wcss.append(model.inertia_)",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:43:27.067274Z",
     "iopub.execute_input": "2026-12-28T17:43:27.067641Z",
     "iopub.status.idle": "2026-12-28T17:45:44.859492Z",
     "shell.execute_reply.started": "2026-12-28T17:43:27.067613Z",
     "shell.execute_reply": "2026-12-28T17:45:44.858431Z"
    }
   },
   "outputs": [
    {
     "name": "stdout",
     "text": "0.2604806493965866\n0.2494153771538332\n0.23094055202934263\n0.23033922868820572\n0.25197307718987655\n0.2371470816215413\n0.24098074713017562\n0.238824546589102\n",
     "output_type": "stream"
    }
   ],
   "execution_count": 38
  },
  {
   "cell_type": "code",
   "source": "import matplotlib.pyplot as plt\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:45:44.860882Z",
     "iopub.execute_input": "2026-12-28T17:45:44.861343Z",
     "iopub.status.idle": "2026-12-28T17:45:44.865786Z",
     "shell.execute_reply.started": "2026-12-28T17:45:44.861304Z",
     "shell.execute_reply": "2026-12-28T17:45:44.864722Z"
    }
   },
   "outputs": [],
   "execution_count": 39
  },
  {
   "cell_type": "code",
   "source": "plt.plot(range(2,10),wcss)\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:45:44.866782Z",
     "iopub.execute_input": "2026-12-28T17:45:44.867111Z",
     "iopub.status.idle": "2026-12-28T17:45:45.176153Z",
     "shell.execute_reply.started": "2026-12-28T17:45:44.867073Z",
     "shell.execute_reply": "2026-12-28T17:45:45.175174Z"
    }
   },
   "outputs": [
    {
     "execution_count": 40,
     "output_type": "execute_result",
     "data": {
      "text/plain": "[<matplotlib.lines.Line2D at 0x7e9c397d7250>]"
     },
     "metadata": {}
    },
    {
     "output_type": "display_data",
     "data": {
      "text/plain": "<Figure size 640x480 with 1 Axes>",
      "image/png": "iVBORw0KGgoAAAANSUhEUgAAAiMAAAGsCAYAAAAPJKchAAAAOnRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjEwLjAsIGh0dHBzOi8vbWF0cGxvdGxpYi5vcmcvlHJYcgAAAAlwSFlzAAAPYQAAD2EBqD+naQAAP/VJREFUeJzt3Xl4VPX9/v97ZrISkkACISQkYU/YwiaSBEERCgJScEMRihXRakGh/eBXse1PFBWt1aq1UtAKKgIKFVBkERdADCD7KmFPQhbClhXINuf3RyASZck6J5N5Pq7r/OGZk8w9uVrn9j1n3i+LYRiGAAAATGI1OwAAAHBtlBEAAGAqyggAADAVZQQAAJiKMgIAAExFGQEAAKaijAAAAFNRRgAAgKkoIwAAwFSUEQAAYCqnKiPr1q3T0KFDFRISIovFoiVLllT4dxiGoX/84x9q27atPD09FRoaqhdffLH6wwIAgHJxMztAReTl5alz584aO3as7rzzzkr9jokTJ+qrr77SP/7xD3Xq1ElnzpzRmTNnqjkpAAAoL4uzDsqzWCxavHixhg8fXnouPz9ff/nLXzR//nxlZmaqY8eOeuWVV3TLLbdIkn766SdFR0drz549ioyMNCc4AAAow6k+prmeCRMmaMOGDVqwYIF27dqle+65R7fddpsOHjwoSfriiy/UsmVLLVu2TC1atFDz5s01btw4VkYAADBRnSkjSUlJmj17thYuXKjevXurVatWmjx5sm666SbNnj1bknTkyBElJiZq4cKF+vDDDzVnzhxt3bpVd999t8npAQBwXU51z8i17N69W8XFxWrbtm2Z8/n5+QoMDJQk2e125efn68MPPyy97r///a+6d++uhIQEProBAMAEdaaM5ObmymazaevWrbLZbGUeq1+/viSpadOmcnNzK1NY2rVrJ6lkZYUyAgCA49WZMtK1a1cVFxcrIyNDvXv3vuI1vXr1UlFRkQ4fPqxWrVpJkg4cOCBJioiIcFhWAADwM6f6Nk1ubq4OHTokqaR8vP766+rbt68CAgIUHh6u0aNH64cfftBrr72mrl276uTJk/rmm28UHR2tIUOGyG63q0ePHqpfv77eeOMN2e12jR8/Xn5+fvrqq69MfnUAALgmpyoja9asUd++fX91/oEHHtCcOXNUWFioF154QR9++KFSUlLUqFEjxcTE6LnnnlOnTp0kSampqXr88cf11VdfycfHR4MGDdJrr72mgIAAR78cAAAgJysjAACg7qkzX+0FAADOiTICAABM5RTfprHb7UpNTZWvr68sFovZcQAAQDkYhqGcnByFhITIar36+odTlJHU1FSFhYWZHQMAAFRCcnKymjVrdtXHnaKM+Pr6Sip5MX5+fianAQAA5ZGdna2wsLDS9/GrcYoycumjGT8/P8oIAABO5nq3WHADKwAAMBVlBAAAmIoyAgAATEUZAQAApqKMAAAAU1FGAACAqSgjAADAVJQRAABgKsoIAAAwFWUEAACYijICAABMRRkBAACmctkyUmw39Nm243r0o62y2w2z4wAA4LJctoxknivQ35bs0cq96Vq+J83sOAAAuCyXLSOB9T31SJ9WkqRXVyWosNhuciIAAFyTy5YRSRrXu4Ua1fdQ4ulzWvBjktlxAABwSS5dRnw83fREvzaSpDe/OaS8/CKTEwEA4HpcuoxI0n09whURWE+ncvP13/VHzY4DAIDLcfky4uFm1eQBkZKkmWsP63RuvsmJAABwLS5fRiRpSKem6hjqp7yCYv3r20NmxwEAwKVQRiRZrRY9fVs7SdLHmxKVfOacyYkAAHAdlJGLbmrTSL3bNFJhsaHXvkowOw4AAC6jQmVk6tSpslgsZY6oqKirXj9nzpxfXe/l5VXl0DXlqdtKXsuSHanak5JlchoAAFxDhVdGOnTooLS0tNJj/fr117zez8+vzPWJiYmVDlvTOob6a2jnEEnS31exOgIAgCO4VfgH3NwUHBxc7ustFkuFrjfb5AFttWJ3mtYdOKn4Q6cU17qR2ZEAAKjTKrwycvDgQYWEhKhly5YaNWqUkpKuvXNpbm6uIiIiFBYWpmHDhmnv3r2VDusIEYE+GtUzXJL08sr9MgyG6AEAUJMqVEZ69uypOXPmaOXKlZoxY4aOHj2q3r17Kycn54rXR0ZG6v3339fSpUs1d+5c2e12xcXF6fjx49d8nvz8fGVnZ5c5HOnxfm3k42HTruNZWr473aHPDQCAq7EYVfhP/8zMTEVEROj111/XQw89dN3rCwsL1a5dO40cOVLTpk276nVTp07Vc88996vzWVlZ8vPzq2zcCnnj6wN64+uDah5YT6v/fLPcbXzxCACAisjOzpa/v/9137+r9A7boEEDtW3bVocOlW+jMHd3d3Xt2vW610+ZMkVZWVmlR3JyclViVsq43i0V6OOhY6fPacFmxz8/AACuokplJDc3V4cPH1bTpk3LdX1xcbF279593es9PT3l5+dX5nC0+pcP0fv6IEP0AACoIRUqI5MnT9batWt17NgxxcfH64477pDNZtPIkSMlSWPGjNGUKVNKr3/++ef11Vdf6ciRI9q2bZtGjx6txMREjRs3rnpfRQ0ZeWO4wgNKhui9zxA9AABqRIXKyPHjxzVy5EhFRkZqxIgRCgwM1MaNG9W4cWNJUlJSktLS0kqvP3v2rB5++GG1a9dOgwcPVnZ2tuLj49W+ffvqfRU1xMPNqskDLw7RW3eEIXoAANSAKt3A6ijlvQGmJtjthoa+vV57U7P1YK/menZoB4c+PwAAzsohN7C6AqvVoqcHlWwTP3cjQ/QAAKhulJFy6N2msW5qXTJE7/XVB8yOAwBAnUIZKaefh+ilaG8qQ/QAAKgulJFy6tTMX7dHN5VhSH9fyRA9AACqC2WkAiYPiJSb1aK1B04q/vAps+MAAFAnUEYqoHkjH91/cYjeKysYogcAQHWgjFTQ47e2UT0Pm3Yez9KKPQzRAwCgqigjFdTY11MP924pSXp1VYIKi+0mJwIAwLlRRirh4T4lQ/SOnsrTJwzRAwCgSigjlVDf002P39pakvTmNwd1roAhegAAVBZlpJLu7xmhsABvncxhiB4AAFVBGakkDzerJg8oGaL3n7VHdCavwOREAAA4J8pIFQyNDlGHED/l5hfp7W8PmR0HAACnRBmpAqvVUrpNPEP0AACoHMpIFfVu00i9WgeqoNiufzJEDwCACqOMVJHF8vPqyOIdKdqXmm1yIgAAnAtlpBpEN2ugIZeG6K3ab3YcAACcCmWkmlwaorcm4aQ2HD5tdhwAAJwGZaSatGjko5E3lgzRe3klQ/QAACgvykg1erxf65IhesmZWskQPQAAyoUyUo2CfL00jiF6AABUCGWkmj3cu4UCfDx05FSePt3CED0AAK6HMlLNfL3cfx6i9zVD9AAAuB7KSA24v2e4wgK8lZGTr9k/HDM7DgAAtRplpAZ4utl+HqK35jBD9AAAuAbKSA0ZGh2i9k39lJNfpH9/xxA9AACuhjJSQ6xWi54aVLJN/EcbEnX8LEP0AAC4EspIDerTppHiWpUM0XudIXoAAFwRZaQGlRmitz1FP6UxRA8AgF+ijNSwzmGXDdFbyRA9AAB+iTLiAJeG6H2XcFIbjzBEDwCAy1FGHKBFIx/dd2OYJOnlFQzRAwDgcpQRB3miXxt5u9u0IzlTq/YyRA8AgEsoIw4S5Oulh3u3kCT9fWWCihiiBwCAJMqIQz3cp+VlQ/SOmx0HAIBagTLiQL5e7prQt2SI3htfH9D5gmKTEwEAYD7KiIONiglXs4YlQ/Te/+Go2XEAADAdZcTBfjlE7yxD9AAALo4yYoLfdg5RO4boAQAgiTJiCqvVoqduK1kd+ZAhegAAF0cZMcnNbRsrtmXJEL1/rj5odhwAAExDGTGJxWLR04NKhuh9tv249qczRA8A4JoqVEamTp0qi8VS5oiKirrmzyxcuFBRUVHy8vJSp06dtHz58ioFrks6hzXQkE6XhuglmB0HAABTVHhlpEOHDkpLSys91q9ff9Vr4+PjNXLkSD300EPavn27hg8fruHDh2vPnj1VCl2X/N+AtrJZLfp2f4Y2MUQPAOCCKlxG3NzcFBwcXHo0atToqte++eabuu222/Tkk0+qXbt2mjZtmrp166a33367SqHrkpaN6+u+HheH6K1kiB4AwPVUuIwcPHhQISEhatmypUaNGqWkpKSrXrthwwb179+/zLmBAwdqw4YN13yO/Px8ZWdnlznqsokXh+htT8rUqr0nzI4DAIBDVaiM9OzZU3PmzNHKlSs1Y8YMHT16VL1791ZOTs4Vr09PT1eTJk3KnGvSpInS0689tXb69Ony9/cvPcLCwioS0+kE+Xlp3KUheqv2M0QPAOBSKlRGBg0apHvuuUfR0dEaOHCgli9frszMTH366afVGmrKlCnKysoqPZKTk6v199dGj/RpqYb13HXkZJ4WbmWIHgDAdVTpq70NGjRQ27ZtdejQlXcRDQ4O1okTZT92OHHihIKDg6/5ez09PeXn51fmqOt8vdw14dY2khiiBwBwLVUqI7m5uTp8+LCaNm16xcdjY2P1zTfflDm3evVqxcbGVuVp66zRMeEKbeCtE9n5mh3PED0AgGuoUBmZPHmy1q5dq2PHjik+Pl533HGHbDabRo4cKUkaM2aMpkyZUnr9xIkTtXLlSr322mvav3+/pk6dqi1btmjChAnV+yrqCE83myYPbCtJmsEQPQCAi6hQGTl+/LhGjhypyMhIjRgxQoGBgdq4caMaN24sSUpKSlJaWlrp9XFxcZo3b55mzZqlzp07a9GiRVqyZIk6duxYva+iDhnWOVRRwb7KuVCkd9YwRA8AUPdZDCfY2CI7O1v+/v7KyspyiftHvkvI0IOzN8vDzarvJt+i0AbeZkcCAKDCyvv+zWyaWuiWto0V0zJABUV2/XP1AbPjAABQoygjtVDJEL12kqT/bWOIHgCgbqOM1FJdwhpocKdgGYb0KkP0AAB1GGWkFps8IFI2q0Xf7M/Qj0fPmB0HAIAaQRmpxVo2rq97Lw3RW/ETQ/QAAHUSZaSWm3RxiN62pEx9tY8hegCAuocyUssF+XnpoZsuDtFbyRA9AEDdQxlxAo/cXDJE7/DJPP1vG0P0AAB1C2XECfh5uWt839aSpH+uPsgQPQBAnUIZcRK/i41QaANvpWdf0Jz4Y2bHAQCg2lBGnISnm03/N6BkiN47aw4p8xxD9AAAdQNlxIkM63L5EL3DZscBAKBaUEaciM1q0VO3RUmS5sQfU2rmeZMTAQBQdZQRJ3NLZGP1bMEQPQBA3UEZcTIlQ/RKVkf+t+24EtJzTE4EAEDVUEacUNfwhhrUMVh2Q3p11X6z4wAAUCWUESc1eWDJEL2vf8rQ5mMM0QMAOC/KiJNq1bi+RtxwaYjefoboAQCcFmXEiU3q30Ze7lZtTTyr1QzRAwA4KcqIE2ty+RC9VQkM0QMAOCXKiJP7w82t1KCeuw5l5OqzbSlmxwEAoMIoI07Oz8tdEy4O0Xt99QFdKGSIHgDAuVBG6oDRMQzRAwA4L8pIHeDlbtOff3NxiN53DNEDADgXykgdMbxryRC97AtFmsEQPQCAE6GM1BE2q0X/77ZISdJshugBAJwIZaQO6RsZpBsvDtF742uG6AEAnANlpA65fIjeoq3HdeAEQ/QAALUfZaSO6RbeULd1KBmi9/eVCWbHAQDguigjddDkgZGyWqSvfzqhLQzRAwDUcpSROqh1UH3d24MhegAA50AZqaMm9msrL3ertiSe1dc/ZZgdBwCAq6KM1FHB/l4a2+viEL2V+1VsZ3UEAFA7UUbqsD/c3Er+3u46mJGr/207bnYcAACuiDJSh/l7/zxE758M0QMA1FKUkTrud7ERCvH3UlrWBX3AED0AQC1EGanjvNxt+vOAkm3i//3dIWWdKzQ5EQAAZVFGXMAdXUMV2eTiEL21DNEDANQulBEXUGaI3g9HlZbFED0AQO1BGXERt0YF6cbmAcovsuuN1QfNjgMAQCnKiIuwWCx66uIQvYVbk3WQIXoAgFqiSmXk5ZdflsVi0aRJk656zZw5c2SxWMocXl5eVXlaVFL3iIYa2KFJyRC9VQzRAwDUDpUuI5s3b9bMmTMVHR193Wv9/PyUlpZWeiQmJlb2aVFFT14cord63wltTWSIHgDAfJUqI7m5uRo1apTeffddNWzY8LrXWywWBQcHlx5NmjSpzNOiGrQO8tWIGxiiBwCoPSpVRsaPH68hQ4aof//+5bo+NzdXERERCgsL07Bhw7R3795rXp+fn6/s7OwyB6rPpP5t5elm1eZjZ/UNQ/QAACarcBlZsGCBtm3bpunTp5fr+sjISL3//vtaunSp5s6dK7vdrri4OB0/fvVZKdOnT5e/v3/pERYWVtGYuIZgfy+NveniEL1VDNEDAJirQmUkOTlZEydO1Mcff1zum1BjY2M1ZswYdenSRTfffLM+++wzNW7cWDNnzrzqz0yZMkVZWVmlR3JyckViohwevThE78CJXM3+4ajZcQAALqxCZWTr1q3KyMhQt27d5ObmJjc3N61du1ZvvfWW3NzcVFx8/UFs7u7u6tq1qw4dOnTVazw9PeXn51fmQPXy93bXE/3aSJJe+PIn/fu7Q9w/AgAwhVtFLu7Xr592795d5tyDDz6oqKgoPfXUU7LZbNf9HcXFxdq9e7cGDx5csaSodmN7Ndep3HzNWHNYr65KUEb2Bf1/QzvIZrWYHQ0A4EIqVEZ8fX3VsWPHMud8fHwUGBhYen7MmDEKDQ0tvafk+eefV0xMjFq3bq3MzEy9+uqrSkxM1Lhx46rpJaCyLBaLnrotSo3re+r5Zfv0wYZEncot0Ov3dpan2/WLJQAA1aFCZaQ8kpKSZLX+/OnP2bNn9fDDDys9PV0NGzZU9+7dFR8fr/bt21f3U6OSxt7UQo18PfV/n+7Ql7vTdDovX7PG3CA/L3ezowEAXIDFcIIbBbKzs+Xv76+srCzuH6lBPxw6pT98tFW5+UVq19RPHzzYQ0F+7JYLAKic8r5/M5sGpXq1bqQFj8SoUX1P/ZSWrTtnxOvIyVyzYwEA6jjKCMroGOqvzx6LU/PAejp+9rzu/s8G7UzONDsWAKAOo4zgV8ID62nRY3HqFOqvM3kFum/WRq1JYKdWAEDNoIzgihrV99T8R2LUu00jnS8s1rgPtuizbVffNRcAgMqijOCq6nu66b8P9NCwLiEqshv686c7NWvdYbNjAQDqGMoIrsnDzap/juiicRdn2by0fL9eWLZPdubZAACqCWUE12W1WvTX29vrmcFRkqT31h/Vnz7doYIiu8nJAAB1AWUE5fZIn1Z6fURnuVktWrojVQ99sFm5+UVmxwIAODnKCCrkzm7N9N4DN6ieh03fHzylkbM26lRuvtmxAABOjDKCCrslMkjzH45RgI+Hdqdk6a4Z8Uo8nWd2LACAk6KMoFI6hzXQ/x6LU1iAtxJPn9NdM+K1JyXL7FgAACdEGUGltWjko/89Fqd2Tf10KrdA987coPUHT5kdCwDgZCgjqJIgXy998ocYxbYMVF5BsR6c86M+35lqdiwAgBOhjKDK/LzcNWdsDw2JbqrCYkNPzN+u99cfNTsWAMBJUEZQLTzdbPrXfV31+7jmkqTnl+3Tyyv2yzDYHA0AcG2UEVQbq9WiZ4e215MDIyVJ/1l7WP+3cKcKi9kcDQBwdZQRVCuLxaLxfVvr73dHy2a16LNtKXr4wy06V8DmaACAK6OMoEaMuCFMs37XXV7uVq1JOKn7392kM3kFZscCANRClBHUmH7tmujjcTFqUM9dO5Izdfd/4pV85pzZsQAAtQxlBDWqe0RDLXo0ViH+XjpyMk93zYjXT2nZZscCANQilBHUuNZBvvrsj70U2cRXGTn5GvGfDdpw+LTZsQAAtQRlBA4R7O+lT/8QqxubBygnv0gPvP+jVuxOMzsWAKAWoIzAYfzruevDh27UwA5NVFBs1x/nbdNHGxPNjgUAMBllBA7l5W7TO6O66/6e4TIM6W9L9ui1rxLYHA0AXBhlBA5ns1r04vCO+lP/tpKkf317SFM+260iNkcDAJdEGYEpLBaLJvZvoxfv6CirRVqwOVmPzt2m8wXFZkcDADgYZQSmGtUzQjNGd5eHm1Vf/3RCo/+7SZnn2BwNAFwJZQSmG9ghWB+P6yk/LzdtTTyre/6zQamZ582OBQBwEMoIaoUezQO08NE4Bft56WBGru6aEa8DJ3LMjgUAcADKCGqNyGBf/e+PcWrV2EdpWRd094x4bTl2xuxYAIAaRhlBrRLawFuLHo1Tt/AGyr5QpFHvbdLqfSfMjgUAqEGUEdQ6DX089PG4GPWLClJ+kV1/+GiLFvyYZHYsAEANoYygVvL2sGnm77prxA3NZDekpz/brbe+OcjmaABQB1FGUGu52ax65a5oTejbWpL0+uoD+tvSPSq2U0gAoC6hjKBWs1gsmjwwUs/9toMsFmnuxiRNmLdNFwrZHA0A6grKCJzCA3HN9fbIbvKwWbViT7oeeP9HZZ0vNDsWAKAaUEbgNIZEN9WcsT3k6+mmTUfP6N6ZG3Qi+4LZsQAAVUQZgVOJa9VIn/whVo19PbU/PUd3vhOvwydzzY4FAKgCygicTvsQP332WJxaNPJRSuZ53T0jXtuTzpodCwBQSZQROKWwgHpa9GisOjfz19lzhbr/3U36bn+G2bEAAJVAGYHTCqzvqXkPx+jmto11vrBY4z7cooVbks2OBQCooCqVkZdfflkWi0WTJk265nULFy5UVFSUvLy81KlTJy1fvrwqTwuU8vF003sP3KA7u4aq2G7oyUW79M6aQ2yOBgBOpNJlZPPmzZo5c6aio6OveV18fLxGjhyphx56SNu3b9fw4cM1fPhw7dmzp7JPDZThbrPqH/d01h/6tJQk/X1lgp77Yp/sbI4GAE6hUmUkNzdXo0aN0rvvvquGDRte89o333xTt912m5588km1a9dO06ZNU7du3fT2229XKjBwJVarRVMGt9Nfh7STJM2JP6YnFmxXfhGbowFAbVepMjJ+/HgNGTJE/fv3v+61GzZs+NV1AwcO1IYNG676M/n5+crOzi5zAOUxrndLvXlfF7nbLFq2K01j52xWzgU2RwOA2qzCZWTBggXatm2bpk+fXq7r09PT1aRJkzLnmjRpovT09Kv+zPTp0+Xv7196hIWFVTQmXNiwLqF6//c95ONh0w+HTuu+WRuVkcPmaABQW1WojCQnJ2vixIn6+OOP5eXlVVOZNGXKFGVlZZUeycl8QwIV07tNYy14JFaN6ntob2q27poRr2On8syOBQC4ggqVka1btyojI0PdunWTm5ub3NzctHbtWr311ltyc3NTcfGvP58PDg7WiRMnypw7ceKEgoODr/o8np6e8vPzK3MAFdWpmb8WPRqn8IB6Sj5zXnfNiNeu45lmxwIA/EKFyki/fv20e/du7dixo/S44YYbNGrUKO3YsUM2m+1XPxMbG6tvvvmmzLnVq1crNja2asmBcmjeyEf/eyxOHUP9dDqvQPfN2qh1B06aHQsAcJkKlRFfX1917NixzOHj46PAwEB17NhRkjRmzBhNmTKl9GcmTpyolStX6rXXXtP+/fs1depUbdmyRRMmTKjeVwJcRWNfTy14JFY3tW6kcwXFGjtns5ZsTzE7FgDgomrfgTUpKUlpaWml/xwXF6d58+Zp1qxZ6ty5sxYtWqQlS5aUlhfAEep7uun93/fQ0M4hKrIbmvTJDr33/RGzYwEAJFkMJ9iqMjs7W/7+/srKyuL+EVSJ3W7ohS9/0vs/HJUkPdKnpZ6+LUpWq8XkZABQ95T3/ZvZNHApVqtFf7u9nZ4eFCVJmrXuiCZ9skPnCopMTgYArosyApdjsVj06M2t9No9nWWzWvT5zlTd/q/12puaZXY0AHBJlBG4rLu6N9PH43qqiZ+njpzM0x3/jtcH8ccYsgcADkYZgUuLaRmoFRP7qF9UkAqK7Xr287165KOtOptXYHY0AHAZlBG4vAAfD733wA16dmh7edisWr3vhAa/9b02HTltdjQAcAmUEUAl95E82KuFPvtjnFo08lFa1gWNfHej3vj6gIrtfGwDADWJMgJcpmOov5Y9fpPu6tZMdkN64+uDuv/djUrLOm92NACosygjwC/4eLrptRGd9c97O8vHw6ZNR89o0Jvfa/W+E9f/YQBAhVFGgKu4o2szLXuitzqG+inzXKEe/nCLpn6+VxcKfz0QEgBQeZQR4BpaXBy099BNLSRJc+KP6c534nX4ZK7JyQCg7qCMANfh6WbT325vr9m/76EAHw/tS8vW0H+t18ItyexJAgDVgDIClFPfqCCtmNhbsS0Dda6gWE8u2qVJn+xQzoVCs6MBgFOjjAAV0MTPS3PH9dTkAW1ls1q0dEfJVvK7jmeaHQ0AnBZlBKggm9WiCbe20ad/iFFoA28lnj6nu2bE673vj8jOniQAUGGUEaCSukcEaPkTvXVbh2AVFht64cufNPaDzTqVm292NABwKpQRoAr867lrxuhuemF4R3m4WbUm4aQGvfm9fjh0yuxoAOA0KCNAFVksFo2OidDnE3qpdVB9nczJ1+j/btKrq/arsNhudjwAqPUoI0A1iQr20xcTbtLIG8NkGNK/vzuse2duUPKZc2ZHA4BajTICVCNvD5um3xmtt+/vKl9PN21LytTgt77Xit1pZkcDgFqLMgLUgNujQ7R8Ym91CWugnAtFeuzjbXpm8W62kgeAK6CMADUkLKCeFj4aq8duaSWLRZq3KUnD3v5BB07kmB0NAGoVyghQg9xtVj11W5Q+HHujGtX3VMKJHP327fWatymJreQB4CLKCOAAvds01oqJvdWnbWNdKLTrmcW7NWHedmWdZyt5AKCMAA7S2NdTc37fQ88MjpKb1aIvd6dp8Jvfa2viWbOjAYCpKCOAA1mtFj3Sp5UWPRan8IB6Ssk8rxEzN+idNYfYSh6Ay6KMACboEtZAy564SUM7h6jYbujvKxM05v0flZFzwexoAOBwlBHAJH5e7nrrvi76+13R8na3af2hUxr0xvdak5BhdjQAcCjKCGAii8WiET3C9MXjvRQV7KvTeQX6/ezNemn5TyooYit5AK6BMgLUAq2DfLVkfC+NiY2QJM1ad0T3/CdeiafzTE4GADWPMgLUEl7uNj0/rKNm/q67/L3dtfN4loa8tV5Ld6SYHQ0AahRlBKhlBnYI1oqJvXVj8wDl5hdp4oIdenLhTp0rKDI7GgDUCMoIUAuFNPDWvId76ol+bWSxSAu3Htft/1qvfanZZkcDgGpHGQFqKTebVX/+TVvNGxejJn6eOnIyT8Pf+UEfxB9jK3kAdQplBKjlYlsFasXEPuoXFaSCIrue/XyvHvloqzLPFZgdDQCqBWUEcAIBPh5674Eb9OzQ9vKwWbV63wkNevN7/Xj0jNnRAKDKKCOAk7BYLHqwVwt99sc4tWjko7SsC7pv1ga98fUBFbOVPAAnRhkBnEzHUH8te/wm3dWtmeyG9MbXB3X/uxuVlnXe7GgAUCmUEcAJ+Xi66bURnfXPezvLx8OmTUfPaNCb3+vrfSfMjgYAFUYZAZzYHV2badkTvdUp1F+Z5wo17sMtmvr5XuUXFZsdDQDKjTICOLkWjXz0v8fiNO6mFpKkOfHHdMe/43X4ZK7JyQCgfCgjQB3g4WbVX29vr9m/76EAHw/tS8vW0H+t16Ktx9mTBECtV6EyMmPGDEVHR8vPz09+fn6KjY3VihUrrnr9nDlzZLFYyhxeXl5VDg3gyvpGBWnFxN6KbRmocwXFmrxwp/70yQ7l5rOVPIDaq0JlpFmzZnr55Ze1detWbdmyRbfeequGDRumvXv3XvVn/Pz8lJaWVnokJiZWOTSAq2vi56W543pq8oC2slktWrIjVUPe+l67jmeaHQ0ArqhCZWTo0KEaPHiw2rRpo7Zt2+rFF19U/fr1tXHjxqv+jMViUXBwcOnRpEmTKocGcG02q0UTbm2jT/8Qo9AG3ko8fU53zYjXe98fkZ09SQDUMpW+Z6S4uFgLFixQXl6eYmNjr3pdbm6uIiIiFBYWdt1VlEvy8/OVnZ1d5gBQcd0jArT8id4a1DFYhcWGXvjyJz30wWadzs03OxoAlKpwGdm9e7fq168vT09PPfroo1q8eLHat29/xWsjIyP1/vvva+nSpZo7d67sdrvi4uJ0/Pjxaz7H9OnT5e/vX3qEhYVVNCaAi/zrueudUd30wvCO8nSz6ruEkxr05veKP3TK7GgAIEmyGBW81b6goEBJSUnKysrSokWL9N5772nt2rVXLSSXKywsVLt27TRy5EhNmzbtqtfl5+crP//n/3LLzs5WWFiYsrKy5OfnV5G4AC6TkJ6jCfO26WBGriwW6Y+3tNKf+reVm40v1gGoftnZ2fL397/u+3eFy8gv9e/fX61atdLMmTPLdf0999wjNzc3zZ8/v9zPUd4XA+D6zhcU6/ll+zT/xyRJUveIhvrniC4KD6xncjIAdU1537+r/J9Ddru9zCrGtRQXF2v37t1q2rRpVZ8WQCV5e9g0/c5O+vf93eTr6aatiWc18I11+iD+GDe3AjBFhcrIlClTtG7dOh07dky7d+/WlClTtGbNGo0aNUqSNGbMGE2ZMqX0+ueff15fffWVjhw5om3btmn06NFKTEzUuHHjqvdVAKiwIdFNtXxib8W0DND5wmI9+/lejXx3o5JOnzM7GgAX41aRizMyMjRmzBilpaXJ399f0dHRWrVqlX7zm99IkpKSkmS1/txvzp49q4cffljp6elq2LChunfvrvj4+HLdXwKg5oUF1NO8cTGauylRL6/Yr01Hz2jgG+v09KAo/S4mQlarxeyIAFxAle8ZcQTuGQFqXtLpc/p//9upjUfOSJJ6tgjQq3d35l4SAJXmsHtGANQN4YElqyTPD+ugeh620lUS7iUBUNMoIwBKWa0WjYltrpUT+/zqXpLE03lmxwNQR1FGAPzKpVWSaZetktz2xvea88NRVkkAVDvKCIArslot+l1sc62a9PMqydQv9rFKAqDaUUYAXNOlb9ywSgKgplBGAFwXqyQAahJlBEC5sUoCoCZQRgBUyNVWSe5jlQRAJVFGAFRK6SrJ8I6q52HTj6ySAKgkygiASrNaLfpdTIRWTeqj2JaBrJIAqBTKCIAqCwuop4/H9WSVBEClUEYAVAtWSQBUFmUEQLW62irJbFZJAFwFZQRAtbvSKslzX+zTfbM26tgpVkkAlEUZAVBjfrVKcuyMbntzHaskAMqgjACoUb9cJblQaGeVBEAZlBEADsEqCYCroYwAcJjLV0niWrFKAqAEZQSAw4UF1NPch1glAVCCMgLAFKySALiEMgLAVFdbJXl/PaskgKugjAAw3ZVWSZ5fxioJ4CooIwBqDVZJANdEGQFQq7BKArgeygiAWunSKskLwzvKh1USoE6jjACotaxWi0bHRGjlL1ZJ7p21gVUSoA6hjACo9S7t3npplWTzsbOskgB1CGUEgFOwWFglAeoqyggAp8IqCVD3UEYAOJ1rrZIcZZUEcDqUEQBO60qrJIPeXKf/skoCOBXKCACndqVVkmmskgBOhTICoE64tEry4h2skgDOhjICoM6wWCwa1bNklaRXa1ZJAGdBGQFQ51zavZVVEsA5UEYA1EmskgDOgzICoE670irJbW+s03vfH1ExqyRArUAZAVDn/XKVJL/Irhe+/En3zmSVBKgNKCMAXMYvV0m2JJaskry++oDSsy6YHQ9wWRbDMGr9OmV2drb8/f2VlZUlPz8/s+MAqAOSz5zT05/t0g+HTkuSbFaL+rcL0uiYCPVq1UhWq8XkhIDzK+/7N2UEgMsyDEPLdqXpww3HtPnY2dLzzQPr6f6e4bq7e5gCfDxMTAg4t/K+f1foY5oZM2YoOjpafn5+8vPzU2xsrFasWHHNn1m4cKGioqLk5eWlTp06afny5RV5SgCoMRaLRUM7h2jho3FaNamPxsRGqL6nm46dPqeXlu9XzPRv9KdPdmjLsTNygv9uA5xWhVZGvvjiC9lsNrVp00aGYeiDDz7Qq6++qu3bt6tDhw6/uj4+Pl59+vTR9OnTdfvtt2vevHl65ZVXtG3bNnXs2LHcIVkZAeAoeflF+mJnquZuStSelOzS81HBvhrVM1zDu4bK18vdxISA83DYxzQBAQF69dVX9dBDD/3qsXvvvVd5eXlatmxZ6bmYmBh16dJF//nPf8r9HJQRAI5mGIZ2Hc/Sx5sS9fnOVF0otEuS6nnYNKxLqEb1DFfHUH+TUwK1W418THO54uJiLViwQHl5eYqNjb3iNRs2bFD//v3LnBs4cKA2bNhQ2acFAIewWCzqHNZAf7+7szZN6a9nh7ZX66D6OldQrPk/Jun2f63X8H//oIVbknW+oNjsuIBTc6voD+zevVuxsbG6cOGC6tevr8WLF6t9+/ZXvDY9PV1NmjQpc65JkyZKT0+/5nPk5+crPz+/9J+zs7OvcTUA1Cz/eu56sFcL/T6uuTYdPaO5GxO1am+6diRnakdypqYt26e7u4fp/p7hah1U3+y4gNOpcBmJjIzUjh07lJWVpUWLFumBBx7Q2rVrr1pIKmP69Ol67rnnqu33AUB1sFgsimkZqJiWgTqZk6+FW5M1b1OSjp89r/d/OKr3fziqmJYBGh0ToQHtg+XhxlZOQHlU+Z6R/v37q1WrVpo5c+avHgsPD9ef//xnTZo0qfTcs88+qyVLlmjnzp1X/Z1XWhkJCwvjnhEAtU6x3dC6gyf18cYkfbv/hC7tMN+ovqfu7dFM9/UIV1hAPXNDAiYp7z0jFV4Z+SW73V6mOFwuNjZW33zzTZkysnr16qveY3KJp6enPD09qxoNAGqczWpR38gg9Y0MUkrmeX3yY5IWbE5WRk6+/v3dYb2z5rD6RgZpVM9w3RIZJBubqQG/UqEyMmXKFA0aNEjh4eHKycnRvHnztGbNGq1atUqSNGbMGIWGhmr69OmSpIkTJ+rmm2/Wa6+9piFDhmjBggXasmWLZs2aVf2vBABMFtrAW38eEKnH+7XR1/tO6ONNSVp/6JS+3Z+hb/dnKLSBt0beGKYRPcIU5Otldlyg1qhQGcnIyNCYMWOUlpYmf39/RUdHa9WqVfrNb34jSUpKSpLV+vNnpHFxcZo3b57++te/6plnnlGbNm20ZMmSCu0xAgDOxt1m1aBOTTWoU1MdOZmr+T8maeHW40rJPK9/fHVAb3x9UAM6NNHonhGKbRUoi4XVErg2toMHAAe4UFis5bvT9PGmJG1N/Hnr+ZaNfC5uPd9MDeqx9TzqFmbTAEAttS81W/N+TNTibSnKu7hHiaebVbdHh2hUTLi6hjVgtQR1AmUEAGq53PwiLd2Rorkbk/RT2s/7KbVr6qfRMeEa1iVU9T2r/D0DwDSUEQBwEoZhaHtypj7emKRlu1KVX1Sy9Xx9TzcN7xqiUT0j1K4p/+6D86GMAIATyjxXoEVbj2vepiQdOZVXer5beAONjonQ4E5N5eVuMzEhUH6UEQBwYoZhaMPh0/p4U5JW7U1X0cXd1BrUc9c93Zvp/p4RatHIx+SUwLVRRgCgjsjIuaBPNydr/o/JSsk8X3q+V+tAje4Zof7tm8jdxtbzqH0oIwBQxxTbDa1JyNDHm5L0XUKGLv3bO8jXU/f1CNN9N4YrpIG3uSGBy1BGAKAOSz5zTgs2J+mTzck6lVsgSbJapFujgjQqJkJ92jRm63mYjjICAC6goMiur/al6+ONSdpw5HTp+WYNvXV/z3CNuCFMjeoz6wvmoIwAgIs5lJGreZuStGhrsrIvFEmS3G0W3daxqUb1DFfPFgFspgaHoowAgIu6UFisL3am6uNNSdqRnFl6vnVQfY3qGa47uzWTv7e7eQHhMigjAADtScnSx5uStHRHis5d3Hrey92qodEhGh0Toc5hDcwNiDqNMgIAKJVzoVBLtpdsPZ9wIqf0fKdQf93fM1yDOzVltQTVjjICAPgVwzC0Lems5m5M0pe701Rwcet5Dzer+rcL0vAuobolMkgebuxbgqqjjAAArulMXoEWbU3Wwi3HdTAjt/R8g3ruuj26qe7oGqpu4Q256RWVRhkBAJSLYRjal5atJdtTtHRHqjJy8ksfCwvw1h1dQjWsa6haNa5vYko4I8oIAKDCiu0lM3EWb0/Ryj1pyrt406skdW7mr+FdQzW0cwh7l6BcKCMAgCo5X1Cs1T+d0JLtKVp74KSKLw7rs1kt6t2mke7oGqoB7YPl7cEUYVwZZQQAUG1O5eZr2c5ULd6Rqp2X7V3i42HTwI7BuqNrqOJaNWILepRBGQEA1IgjJ3O1ZEeqlmxPUdKZc6Xng3w99dvOIRreNVQdQvy48RWUEQBAzSr5mnCmlmxP0Re7UpV5rrD0sTZB9TW8a6iGdQlRs4b1TEwJM1FGAAAOU1Bk19oDJ7Vke4pW/3SidP8SSbqxRYDu7BqqQWys5nIoIwAAU2RfKNTK3elavD1FG4+e1qV3GQ+bVf3aBWl411DdEtlYnm7c+FrXUUYAAKZLzTyvz3emavG2lDLb0Pt7u2vIxY3Vuoc3lJUbX+skyggAoFb56eLGakt2pOhE9s8bqzVr6K3hXUI1vGuoWgexsVpdQhkBANRKxXZDm46UbKy2Yk+6cvOLSh+Lbuav4V1KNlZr7MvGas6OMgIAqPXOFxTr68s2Viu6bGO1m1pf3FitQxPV83AzOSkqgzICAHAqp3Pz9eXuNC3enqLtSZml5+t52DSwQ7CGdw1Vr1aBcrMxUdhZUEYAAE7r2Kk8LdmRoiXbU3Ts9M8bqzWqX7Kx2p3d2FjNGVBGAABOzzAM7UjO1OLtKfpiZ6rOXraxWuug+rqja6h+2zlEYQFsrFYbUUYAAHVKYbFd6w6c1OLtKVq974TyL99YrXmAhncN1ZBOTeVfj43VagvKCACgzsq5UKiVe9K1ZEeK4g+X3Vitb1Rj3dE1VH2jgthYzWSUEQCAS0jPuqDPd6Zo8fZU/ZSWXXrez8tNQ6JDdEfXUN0QwcZqZqCMAABczv70bC3enqKl21OVnn2h9HxoA28N71pSTFoH+ZqY0LVQRgAALstuN7Tx6Gkt2Z6iFbvTlXPZxmodQ/00vEvJja9Bfl4mpqz7KCMAAEi6UFisb37K0OLtKVqTkFG6sZrVIvW6uLFa//ZN5OfFja/VjTICAMAvnMkr0Je707Rke4q2Jp4tPe9mtah7REP1jQpS38ggtW1Snz1MqgFlBACAa0g8naelO1L1+c5UHcrILfNYaANv3RLZWH0jgxTXOpDt6CuJMgIAQDklnT6nNQcy9N3+DMUfPl1mDxMPN6tiWgaq78Vy0ryRj4lJnQtlBACASrhQWKwNh0/ru4QMfbs/Q8fPni/zeMtGProlMkh9oxrrxhYB7GVyDZQRAACqyDAMHT6Zp+/2Z+i7hAz9ePRM6Q2wUskQv7hWjXRrVJBuiWyskAbeJqatfSgjAABUs5wLhfrh0Cl9t/+kvkvIUEZOfpnHo4J9dUtkkG6NClK38AYuP2G4RsrI9OnT9dlnn2n//v3y9vZWXFycXnnlFUVGRl71Z+bMmaMHH3ywzDlPT09duHDhKj/xa5QRAEBtYxiG9qVlX1w1OantSWd12aKJfL3c1KdtyX0mN7dtrMa+nuaFNUl5378rdHvw2rVrNX78ePXo0UNFRUV65plnNGDAAO3bt08+Ple/ocfPz08JCQml/8zXpQAAzs5isahDiL86hPhrwq1tdDavQOsOntR3+zO09sBJnT1XqC93penLXWmSpM7N/C/eaxKk6FB/tqe/TJU+pjl58qSCgoK0du1a9enT54rXzJkzR5MmTVJmZmZln4aVEQCAUym2G9p5PFNr9mfo24QM7UnJLvN4oI+Hbr747Zw+bRrX2UnDNbIy8ktZWVmSpICAgGtel5ubq4iICNntdnXr1k0vvfSSOnTocNXr8/PzlZ//8+dw2dnZV70WAIDaxma1qFt4Q3ULb6g/D4hURvYFrTlwUmsSMvT9gVM6nVegz7al6LNtKRevbVC64VpUsK/LfYJQ6ZURu92u3/72t8rMzNT69euvet2GDRt08OBBRUdHKysrS//4xz+0bt067d27V82aNbviz0ydOlXPPffcr86zMgIAcHaFxXZtOXZWaxJKvqFz4ETZDdeC/bzUN6pk1aRX60by8XTeDddq/Ns0jz32mFasWKH169dftVRcSWFhodq1a6eRI0dq2rRpV7zmSisjYWFhlBEAQJ2TfOZcyarJ/gz9cPiULhRetuGazaobWwSU7AYbFaSWjXycatWkRsvIhAkTtHTpUq1bt04tWrSocLh77rlHbm5umj9/frmu554RAIAruFBYrI1HTmtNwkl9uz9DSWfOlXk8IrCe+kaW7GkS0zJQXu61e8O1GikjhmHo8ccf1+LFi7VmzRq1adOmwsGKi4vVoUMHDR48WK+//nq5foYyAgBwNYZh6Mipkg3X1iSc1Kajp1VY/PNbtpe7Vb1aNdItUUHqG9lYzRrWMzHtldVIGfnjH/+oefPmaenSpWX2FvH395e3d8muc2PGjFFoaKimT58uSXr++ecVExOj1q1bKzMzU6+++qqWLFmirVu3qn379tX6YgAAqKty84v0w6FTJfea7D+p9Oyy+3W1Cap/cSfYIN3QvKHca8GGazXybZoZM2ZIkm655ZYy52fPnq3f//73kqSkpCRZrT//Ac6ePauHH35Y6enpatiwobp37674+PhyFxEAACDV93TTwA7BGtghWIZhaH96jr7dn6E1CRnamnhWBzNydTAjVzPXHZGvp5tuatNIfaOCdEvbxgry8zI7/jWxHTwAAE4u81yBvj94quQjnQMndSavoMzjHUP9Lt5rEqQuYQ1kc9CGa8ymAQDABdnthnalZJWumuw6nlXm8Yb13HVz25Jv5/Rp01gNfTxqLAtlBAAA6GROvtYeKNmmft3Bk8q5UFT6mNUidQ1vqL6RjXVvj/Bqn59DGQEAAGUUFtu1LfGsvksoKScJJ3JKH1v3ZF+FB1bvN3Icsh08AABwHu42q3q2DFTPloF6elCUUjLPa01ChvalZld7EakIyggAAC4qtIG3RvWMMDuGzP8SMgAAcGmUEQAAYCrKCAAAMBVlBAAAmIoyAgAATEUZAQAApqKMAAAAU1FGAACAqSgjAADAVJQRAABgKsoIAAAwFWUEAACYijICAABM5RRTew3DkCRlZ2ebnAQAAJTXpfftS+/jV+MUZSQnJ0eSFBYWZnISAABQUTk5OfL397/q4xbjenWlFrDb7UpNTZWvr68sFku1/d7s7GyFhYUpOTlZfn5+1fZ7nYmr/w14/a79+iX+Bq7++iX+BjX5+g3DUE5OjkJCQmS1Xv3OEKdYGbFarWrWrFmN/X4/Pz+X/B/g5Vz9b8Drd+3XL/E3cPXXL/E3qKnXf60VkUu4gRUAAJiKMgIAAEzl0mXE09NTzz77rDw9Pc2OYhpX/xvw+l379Uv8DVz99Uv8DWrD63eKG1gBAEDd5dIrIwAAwHyUEQAAYCrKCAAAMBVlBAAAmMoly8j06dPVo0cP+fr6KigoSMOHD1dCQoLZsRxmxowZio6OLt3gJjY2VitWrDA7lmlefvllWSwWTZo0yewoDjN16lRZLJYyR1RUlNmxHColJUWjR49WYGCgvL291alTJ23ZssXsWA7TvHnzX/1vwGKxaPz48WZHc4ji4mL97W9/U4sWLeTt7a1WrVpp2rRp152hUpfk5ORo0qRJioiIkLe3t+Li4rR582ZTsjjFDqzVbe3atRo/frx69OihoqIiPfPMMxowYID27dsnHx8fs+PVuGbNmunll19WmzZtZBiGPvjgAw0bNkzbt29Xhw4dzI7nUJs3b9bMmTMVHR1tdhSH69Chg77++uvSf3Zzc51/HZw9e1a9evVS3759tWLFCjVu3FgHDx5Uw4YNzY7mMJs3b1ZxcXHpP+/Zs0e/+c1vdM8995iYynFeeeUVzZgxQx988IE6dOigLVu26MEHH5S/v7+eeOIJs+M5xLhx47Rnzx599NFHCgkJ0dy5c9W/f3/t27dPoaGhjg1jwMjIyDAkGWvXrjU7imkaNmxovPfee2bHcKicnByjTZs2xurVq42bb77ZmDhxotmRHObZZ581OnfubHYM0zz11FPGTTfdZHaMWmXixIlGq1atDLvdbnYUhxgyZIgxduzYMufuvPNOY9SoUSYlcqxz584ZNpvNWLZsWZnz3bp1M/7yl784PI9LfkzzS1lZWZKkgIAAk5M4XnFxsRYsWKC8vDzFxsaaHcehxo8fryFDhqh///5mRzHFwYMHFRISopYtW2rUqFFKSkoyO5LDfP7557rhhht0zz33KCgoSF27dtW7775rdizTFBQUaO7cuRo7dmy1DiOtzeLi4vTNN9/owIEDkqSdO3dq/fr1GjRokMnJHKOoqEjFxcXy8vIqc97b21vr1693fCCH159apri42BgyZIjRq1cvs6M41K5duwwfHx/DZrMZ/v7+xpdffml2JIeaP3++0bFjR+P8+fOGYRgutzKyfPly49NPPzV27txprFy50oiNjTXCw8ON7Oxss6M5hKenp+Hp6WlMmTLF2LZtmzFz5kzDy8vLmDNnjtnRTPHJJ58YNpvNSElJMTuKwxQXFxtPPfWUYbFYDDc3N8NisRgvvfSS2bEcKjY21rj55puNlJQUo6ioyPjoo48Mq9VqtG3b1uFZXL6MPProo0ZERISRnJxsdhSHys/PNw4ePGhs2bLFePrpp41GjRoZe/fuNTuWQyQlJRlBQUHGzp07S8+5Whn5pbNnzxp+fn4u81Gdu7u7ERsbW+bc448/bsTExJiUyFwDBgwwbr/9drNjONT8+fONZs2aGfPnzzd27dplfPjhh0ZAQIBLFdJDhw4Zffr0MSQZNpvN6NGjhzFq1CgjKirK4VlcuoyMHz/eaNasmXHkyBGzo5iuX79+xiOPPGJ2DIdYvHhx6f/5Lh2SDIvFYthsNqOoqMjsiKa44YYbjKefftrsGA4RHh5uPPTQQ2XOvfPOO0ZISIhJicxz7Ngxw2q1GkuWLDE7ikM1a9bMePvtt8ucmzZtmhEZGWlSIvPk5uYaqamphmEYxogRI4zBgwc7PINL3jNiGIYmTJigxYsX69tvv1WLFi3MjmQ6u92u/Px8s2M4RL9+/bR7927t2LGj9Ljhhhs0atQo7dixQzabzeyIDpebm6vDhw+radOmZkdxiF69ev3q6/wHDhxQRESESYnMM3v2bAUFBWnIkCFmR3Goc+fOyWot+xZos9lkt9tNSmQeHx8fNW3aVGfPntWqVas0bNgwh2dwne/yXWb8+PGaN2+eli5dKl9fX6Wnp0uS/P395e3tbXK6mjdlyhQNGjRI4eHhysnJ0bx587RmzRqtWrXK7GgO4evrq44dO5Y55+Pjo8DAwF+dr6smT56soUOHKiIiQqmpqXr22Wdls9k0cuRIs6M5xJ/+9CfFxcXppZde0ogRI/Tjjz9q1qxZmjVrltnRHMput2v27Nl64IEHXOqr3ZI0dOhQvfjiiwoPD1eHDh20fft2vf766xo7dqzZ0Rxm1apVMgxDkZGROnTokJ588klFRUXpwQcfdHwYh6/F1AKSrnjMnj3b7GgOMXbsWCMiIsLw8PAwGjdubPTr18/46quvzI5lKle7Z+Tee+81mjZtanh4eBihoaHGvffeaxw6dMjsWA71xRdfGB07djQ8PT2NqKgoY9asWWZHcrhVq1YZkoyEhASzozhcdna2MXHiRCM8PNzw8vIyWrZsafzlL38x8vPzzY7mMJ988onRsmVLw8PDwwgODjbGjx9vZGZmmpLFYhgutN0cAACodVzynhEAAFB7UEYAAICpKCMAAMBUlBEAAGAqyggAADAVZQQAAJiKMgIAAExFGQEAAKaijAAAAFNRRgAAgKkoIwAAwFSUEQAAYKr/HzKIm6UUZbW4AAAAAElFTkSuQmCC\n"
     },
     "metadata": {}
    }
   ],
   "execution_count": 40
  },
  {
   "cell_type": "code",
   "source": "from sklearn.preprocessing import StandardScaler\n\nscaler = StandardScaler()\nx_scaled = scaler.fit_transform(x.drop('cluster', axis=1, errors='ignore'))\n\nmodel = KMeans(n_clusters=3, random_state=42)\ndf['cluster'] = model.fit_predict(x_scaled)",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:45:45.178015Z",
     "iopub.execute_input": "2026-12-28T17:45:45.178444Z",
     "iopub.status.idle": "2026-12-28T17:45:45.350069Z",
     "shell.execute_reply.started": "2026-12-28T17:45:45.178417Z",
     "shell.execute_reply": "2026-12-28T17:45:45.349337Z"
    }
   },
   "outputs": [],
   "execution_count": 41
  },
  {
   "cell_type": "code",
   "source": "df[['cluster']]\n",
   "metadata": {
    "trusted": true,
    "execution": {
     "iopub.status.busy": "2026-12-28T17:45:45.350928Z",
     "iopub.execute_input": "2026-12-28T17:45:45.351193Z",
     "iopub.status.idle": "2026-12-28T17:45:45.369706Z",
     "shell.execute_reply.started": "2026-12-28T17:45:45.351167Z",
     "shell.execute_reply": "2026-12-28T17:45:45.368691Z"
    }
   },
   "outputs": [
    {
     "execution_count": 42,
     "output_type": "execute_result",
     "data": {
      "text/plain": "       cluster\n0            0\n1            1\n2            0\n3            0\n4            1\n...        ...\n45587        2\n45588        0\n45590        1\n45591        0\n45592        1\n\n[37918 rows x 1 columns]",
      "text/html": "<div>\n<style scoped>\n    .dataframe tbody tr th:only-of-type {\n        vertical-align: middle;\n    }\n\n    .dataframe tbody tr th {\n        vertical-align: top;\n    }\n\n    .dataframe thead th {\n        text-align: right;\n    }\n</style>\n<table border=\"1\" class=\"dataframe\">\n  <thead>\n    <tr style=\"text-align: right;\">\n      <th></th>\n      <th>cluster</th>\n    </tr>\n  </thead>\n  <tbody>\n    <tr>\n      <th>0</th>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>1</th>\n      <td>1</td>\n    </tr>\n    <tr>\n      <th>2</th>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>3</th>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>4</th>\n      <td>1</td>\n    </tr>\n    <tr>\n      <th>...</th>\n      <td>...</td>\n    </tr>\n    <tr>\n      <th>45587</th>\n      <td>2</td>\n    </tr>\n    <tr>\n      <th>45588</th>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>45590</th>\n      <td>1</td>\n    </tr>\n    <tr>\n      <th>45591</th>\n      <td>0</td>\n    </tr>\n    <tr>\n      <th>45592</th>\n      <td>1</td>\n    </tr>\n  </tbody>\n</table>\n<p>37918 rows × 1 columns</p>\n</div>"
     },
     "metadata": {}
    }
   ],
   "execution_count": 42
  },
  {
   "cell_type": "code",
   "source": "",
   "metadata": {
    "trusted": true
   },
   "outputs": [],
   "execution_count": null
  },
  {
   "cell_type": "markdown",
   "source": [
    "## Sonuç\n",
    "\n",
    "Temizlik sonrası 37.918 kayıt ve 26 sütun kaldı. Üç küme için silhouette skoru 0,2494 hesaplandı. `k=2` ile `k=9` arasındaki taramada en yüksek değer `k=2` için 0,2605 oldu ve hiçbir küme sayısı güçlü bir ayrışma eşiğine ulaşmadı. Ölçeklendirilmiş veride üç küme etiketi üretilmiş olsa da düşük silhouette değerleri kümelerin iç içe geçtiğini ve operasyonel açıdan belirgin biçimde ayrışmadığını gösteriyor. Anlamlı sonuç için koordinat dönüşümü, farklı özellik mühendisliği ve yoğunluk tabanlı alternatifler denenmelidir."
   ],
   "metadata": {}
  }
 ]
}
