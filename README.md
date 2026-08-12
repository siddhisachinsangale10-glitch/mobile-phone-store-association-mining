# 📱 Mobile Phone Store Sales - Association Rule Mining

## 📌 Project Overview

This project applies Association Rule Mining techniques to a
Mobile Phone Store Sales transactional dataset.

The main objective is to identify frequently purchased products
and discover meaningful relationships between products.

The following algorithms are implemented:

- Apriori
- FP-Growth

## 📊 Dataset

The dataset contains:

- 10 transactions
- 8 unique products

### Products

- Mobile Phone
- Charger
- Mobile Cover
- Tempered Glass
- Earphones
- Power Bank
- USB Cable
- Smart Watch

## 🔍 Algorithms

### Apriori

Apriori identifies frequent itemsets using candidate generation
and pruning based on minimum support.

### FP-Growth

FP-Growth uses an FP-Tree structure to discover frequent patterns
without candidate generation.

## 📏 Association Rule Metrics

The project uses:

### Support

Support measures how frequently an itemset appears in the dataset.

### Confidence

Confidence measures how often the consequent occurs when the
antecedent occurs.

### Lift

Lift measures the strength of association between two itemsets.

## ⚙️ Parameters

Minimum Support: 20%

Minimum Support Count: 2 transactions

Minimum Confidence: 30%

## 💡 Business Insights

The analysis shows strong relationships between mobile phones
and accessories such as:

- Mobile Phone + Charger
- Mobile Phone + Cover
- Mobile Phone + Tempered Glass
- Mobile Phone + Earphones

These relationships can be used for:

- Product recommendations
- Combo offers
- Cross-selling
- Inventory management
- Product placement

## 🛠️ Technologies Used

- Python
- Pandas
- MLxtend
- Google Colab
- Jupyter Notebook
- GitHub

  📁 Project Files
Mobile-Phone-Store-Association-Mining/
│
├── Mobile_Phone_Store_Association_Mining.ipynb
│
└── README.md
