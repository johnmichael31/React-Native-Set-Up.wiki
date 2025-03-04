### Step-by-Step Guide to Setting Up React Native with Expo  

#### **Step 1: Download Necessary Tools**  
1. Visit the official [[React Native website](https://reactnative.dev/)](https://reactnative.dev/)  
2. Download and install:  
   - [[Node.js](https://nodejs.org/)](https://nodejs.org/)  
   - [[Visual Studio Code (VS Code)](https://code.visualstudio.com/)](https://code.visualstudio.com/)  

#### **Step 2: Verify Installation**  
1. Open **Command Prompt** or **Terminal**  
2. Check Node.js version:  
   ```sh
   node -v
   ```  
3. Check Git version:  
   ```sh
   git -v
   ```  

#### **Step 3: Install VS Code Extensions**  
1. Open **VS Code**  
2. Go to **Extensions** (Ctrl + Shift + X)  
3. Search and install:  
   - **Expo Tools**  
   - **React Native Tools**  

#### **Step 4: Install Expo and Create a New Project**  
1. Visit [[Expo’s Documentation](https://expo.dev/)](https://expo.dev/)  
2. Open **Terminal/Command Prompt**  
3. Run the command to create a new React Native project:  
   ```sh
   npx create-expo-app@latest
   ```  
4. If prompted, type **y**  
5. Enter a project name (e.g., `react-native-app`)  

#### **Step 5: Navigate to the Project Directory**  
1. Move into the project folder:  
   ```sh
   cd react-native-app
   ```  
2. Install dependencies:  
   ```sh
   npm install
   ```  

#### **Step 6: Set Up Development Environment**  
1. Select **Android Device** for testing  
2. Install **Expo Go** on your mobile device:  
   - Open **Google Play Store**  
   - Search and install **Expo Go**  

#### **Step 7: Start Development Server**  
1. Run the command:  
   ```sh
   npx expo start
   ```  
2. Scan the **QR Code** with **Expo Go**  
3. Ensure both your computer and mobile device are connected to the **same Wi-Fi network**  

#### **Step 8: Troubleshooting (If Needed)**  
1. If issues arise, visit the **"Having Problems"** section in the Expo Docs  

#### **Step 9: Run the Project in a Web Browser**  
1. Open **Dev Tools** in your browser  
2. Click **Toggle Device Toolbar** to check responsiveness  

#### **Step 10: Modify the App**  
1. Open `tabs/index.tsx`  
2. Change the title to:  
   ```tsx
   <Text>Hello World</Text>
   ```  

