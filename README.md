# Gemini File Upload Limitation (Duplicate Filename Issue)

## 🚨 Problem

While using Google Gemini, I found that it does not allow uploading multiple files with the same filename.

## 🔍 Steps to Reproduce

1. Upload a file (e.g., Button.js)
2. Try uploading another file with the same name
3. Upload is blocked

## ❌ Current Behavior

- Duplicate filenames are not allowed
- Prevents comparison of similar components

## ✅ Expected Behavior

- Allow duplicate filenames with unique identifiers
- OR provide versioning (Button_v1, Button_v2)

## 💡 Why This Matters

In real-world full-stack development:
- Same filenames exist across different modules
- Developers need to compare similar components
- This restriction affects workflow efficiency

## 🛠 Suggested Solutions

1. Internal unique ID for files
2. Versioning system
3. Context-based file handling

## 📸 Proof

(Add your screenshot here)

## 🚀 Author

Full-stack developer exploring real-world system improvements.
