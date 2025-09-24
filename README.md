# 📊 WhatsApp Chat Analyzer

A comprehensive data analysis tool for WhatsApp chat exports built with Streamlit. This application provides detailed insights into chat patterns, user activity, and communication trends with interactive visualizations.

## ✨ Features

### 📈 Statistical Analysis
- **Message Count**: Total messages sent by user or overall
- **Word Count**: Total words used in conversations
- **Media Messages**: Count of shared media files
- **Link Analysis**: Number of links shared

### 📊 Visualizations
- **Timeline Analysis**: Monthly and daily message trends
- **Activity Maps**: Most active days and months
- **Activity Heatmap**: Weekly activity patterns by hour
- **Word Cloud**: Visual representation of most used words
- **Emoji Analysis**: Most frequently used emojis with pie chart

### 👥 User Analytics
- **Busy Users**: Ranking of most active participants
- **Individual Analysis**: Per-user statistics and patterns
- **Common Words**: Most frequently used words (excluding stop words)

## 🚀 Getting Started

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Installation

1. **Clone or download this repository**
   ```bash
   git clone <repository-url>
   cd data_science_proj
   ```

2. **Install required dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   streamlit run app.py
   ```

4. **Open your browser**
   The app will automatically open at `http://localhost:8501`

## 📱 How to Export WhatsApp Chat

### For Android:
1. Open the chat you want to analyze
2. Tap the three dots menu (⋮) → More → Export chat
3. Choose "Without media" for faster processing
4. Save the .txt file to your device

### For iPhone:
1. Open the chat you want to analyze
2. Tap the contact/group name at the top
3. Tap "Export Chat"
4. Choose "Without Media"
5. Save the .txt file

## 💻 Usage

1. **Launch the application** using `streamlit run app.py`
2. **Upload your chat file** using the sidebar file uploader
3. **Select user** from the dropdown (or choose "Overall" for group analysis)
4. **Click "Show Analysis"** to generate comprehensive insights
5. **Explore the results** through various charts and statistics

## 🎯 Analysis Types

### Overall Analysis
- Group-wide statistics and trends
- Most active members ranking
- Comprehensive activity patterns

### Individual Analysis
- Personal messaging patterns
- Activity timelines
- Word usage and emoji preferences

## 📋 Project Structure

```
data_science_proj/
├── app.py              # Main Streamlit application
├── helper.py           # Analysis and visualization functions
├── preprocess.py       # Data preprocessing utilities
├── hinglish.txt        # Stop words for Hinglish text
├── requirements.txt    # Python dependencies
└── README.md          # This file
```

## 🔧 Technical Details

### Dependencies
- **streamlit**: Web app framework
- **pandas**: Data manipulation and analysis
- **matplotlib**: Plotting library
- **seaborn**: Statistical data visualization
- **wordcloud**: Word cloud generation
- **urlextract**: URL extraction from text
- **emoji**: Emoji data and utilities

### Data Processing
- Regex-based message parsing
- DateTime feature extraction
- User identification and categorization
- Stop word filtering for text analysis

## 🌍 Language Support

The application includes Hinglish (Hindi-English) stop words filtering for better text analysis in multilingual chats.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## ⚠️ Privacy Notice

- All analysis is performed locally on your machine
- No chat data is stored or transmitted externally
- Your privacy and data security are maintained

## 🐛 Troubleshooting

### Common Issues:

**File Upload Error**: Ensure your chat export is in .txt format and properly formatted

**Empty Visualizations**: Check that your chat file contains messages in the expected format (DD/MM/YYYY, HH:MM - format)

**Missing Dependencies**: Run `pip install -r requirements.txt` to install all required packages

## 📞 Support

If you encounter any issues or have questions, please:
1. Check the troubleshooting section above
2. Review the chat export format requirements
3. Open an issue in the repository

---

**Made with ❤️ using Streamlit and Python**