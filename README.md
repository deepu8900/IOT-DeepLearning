🍎 IoT-Based Deep Learning Food Quality Control System
📘 Overview

This project presents an IoT-integrated Deep Learning system for automated food quality assessment.
It combines sensor-based data collection with image-based deep learning models (CNN + LSTM) to monitor food freshness and detect spoilage in real-time.

The system leverages IoT sensors (temperature, humidity, and gas) along with a camera module to collect multimodal data.
Using this data, deep learning models analyze visual and environmental parameters to classify the food state into:

✅ Fresh

⚠️ Moderately Spoiled

❌ Spoiled

🧠 Research Context

This work was published as part of an academic conference research paper under Lovely Professional University (LPU).
It focuses on solving key challenges in food safety through automation, scalability, and AI-driven decision-making.

Paper Title: IoT-Based Deep Learning Food Quality Control System
Authors: Nitesh Kumar, Deepanshu Khurana
Affiliation: Department of Computer Science and Engineering, Lovely Professional University
Accuracy Achieved: 94.6% (Hybrid CNN–LSTM Model)

⚙️ System Architecture
[ IoT Sensors + Camera ] 
          ↓
     [ Data Preprocessing ]
          ↓
   [ Deep Learning Models ]
      ├── CNN (Image-based)
      └── LSTM (Sensor-based)
          ↓
 [ Fusion Layer → Quality Score ]
          ↓
   [ Alert & Dashboard System ]

🧩 Tech Stack
Category	Technologies Used
Programming Language	Python
Libraries & Frameworks	TensorFlow, Keras, NumPy, Pandas, Matplotlib, Scikit-learn
Hardware/IoT	Temperature, Humidity, Gas Sensors, Camera Module
Deployment	Raspberry Pi / Cloud Integration
Model Type	Hybrid CNN + LSTM
Optimizer	Adam
Loss Function	Categorical Cross-Entropy
Accuracy	94.6%
📊 Key Features

✅ Real-time food quality monitoring using IoT sensors
✅ Hybrid CNN–LSTM architecture for multimodal learning
✅ Transfer learning with InceptionV3 backbone
✅ Data augmentation and normalization pipeline
✅ Cloud-based data storage and dashboard alert system
✅ Model quantization for Raspberry Pi deployment

🧪 Experimental Results

Testing Accuracy: 94.6%

Loss: 0.23

Recall for “Spoiled” category: 97.8%

Validation: Cross-domain, Noisy-sensor, and Ablation tests

The model showed robust generalization, minimal overfitting, and real-time performance suitable for field deployment.

🚀 Future Improvements

Integration with cloud-edge hybrid systems for large-scale deployment

Enhanced data fusion for new food categories

Implementation of MobileNet or TinyML for embedded devices

Explainable AI (XAI) integration for interpretability

📄 Research Certificate

The publication was officially recognized and presented at a conference.
📜 Certificate ID: DLRO11082025177
🏛️ Institution: Lovely Professional University
