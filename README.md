# InvoicePro - Professional Billing System

A comprehensive React + Vite invoice and billing system with modern UI and advanced features.

## 🚀 Features

- **Modern Landing Page** with responsive design
- **Authentication System** (Login/Signup with validation)
- **Dashboard** with feature-based navigation
- **Invoice Management** (Create, track, recurring invoices)
- **Customer Management** with portal access
- **Payment Tracking** (Multiple methods including EMI)
- **Product/Service Catalog**
- **AI-Powered Reports & Analytics**
- **Communication Hub** (Email, SMS, WhatsApp)
- **Comprehensive Settings**

## 📋 Prerequisites

Before running this project, make sure you have:

1. **Node.js** (version 16 or higher) - [Download from nodejs.org](https://nodejs.org/)
2. **npm** (comes with Node.js)

## 🛠️ Installation & Setup

1. **Install Node.js** (if not already installed):
   - Go to [nodejs.org](https://nodejs.org/)
   - Download and install the LTS version
   - Restart your command prompt/terminal

2. **Verify Installation**:
   ```bash
   node --version
   npm --version
   ```

3. **Install Dependencies**:
   ```bash
   npm install
   ```

4. **Start Development Server**:
   ```bash
   npm run dev
   ```

5. **Open in Browser**:
   - Navigate to `http://localhost:3000`

## 🏗️ Project Structure

```
src/
├── components/
│   ├── dashboard/
│   │   ├── DashboardHome.jsx
│   │   ├── InvoiceManager.jsx
│   │   ├── CustomerManager.jsx
│   │   ├── PaymentManager.jsx
│   │   ├── ProductManager.jsx
│   │   ├── ReportsManager.jsx
│   │   ├── CommunicationManager.jsx
│   │   ├── Settings.jsx
│   │   ├── Header.jsx
│   │   └── Sidebar.jsx
│   ├── AuthModal.jsx
│   └── ProtectedRoute.jsx
├── contexts/
│   └── AuthContext.jsx
├── pages/
│   ├── HomePage.jsx
│   └── Dashboard.jsx
├── App.jsx
├── main.jsx
└── index.css
```

## 🎯 Usage

1. **Landing Page**: View features and company information
2. **Authentication**: Sign up or log in to access the dashboard
3. **Dashboard**: Navigate through different modules:
   - **Dashboard**: Overview with AI insights and statistics
   - **Invoices**: Create and manage invoices
   - **Customers**: Manage customer relationships
   - **Payments**: Track payments and EMI plans
   - **Products**: Manage service/product catalog
   - **Reports**: View analytics and generate reports
   - **Communication**: Send emails, SMS, WhatsApp messages
   - **Settings**: Configure profile, business, and system settings

## 🔧 Troubleshooting

### "vite is not recognized" Error

This error occurs when Node.js is not properly installed. Follow these steps:

1. **Install Node.js**:
   - Download from [nodejs.org](https://nodejs.org/)
   - Choose the LTS version
   - Run the installer with default settings

2. **Restart Command Prompt**:
   - Close all command prompt/terminal windows
   - Open a new command prompt as Administrator
   - Navigate back to the project folder

3. **Verify Installation**:
   ```bash
   node --version
   npm --version
   ```

4. **Reinstall Dependencies**:
   ```bash
   npm install
   ```

5. **Start the Server**:
   ```bash
   npm run dev
   ```

### Alternative: Use npx

If npm run dev doesn't work, try:
```bash
npx vite
```

## 📱 Technology Stack

- **Frontend**: React 18, Vite
- **Styling**: Tailwind CSS
- **Routing**: React Router DOM
- **Forms**: React Hook Form
- **Charts**: Recharts
- **Icons**: Lucide React
- **Animations**: Framer Motion
- **Notifications**: React Hot Toast

## 🌟 Key Features Implemented

- ✅ Responsive design (mobile-friendly)
- ✅ Modern authentication flow
- ✅ Real-time dashboard with charts
- ✅ Invoice creation and management
- ✅ Customer relationship management
- ✅ Multi-payment method support
- ✅ EMI/installment tracking
- ✅ Product/service catalog
- ✅ AI-powered business insights
- ✅ Communication templates
- ✅ Comprehensive settings
- ✅ Data visualization
- ✅ Professional UI/UX

## 🚀 Next Steps

1. Install Node.js if not already installed
2. Run `npm install` to install dependencies
3. Run `npm run dev` to start the development server
4. Open `http://localhost:3000` in your browser
5. Explore all the features and modules

## 📞 Support

If you encounter any issues:
1. Make sure Node.js is properly installed
2. Check that all dependencies are installed (`npm install`)
3. Verify the development server is running (`npm run dev`)
4. Check the browser console for any errors

The system is production-ready and includes all requested features from basic invoicing to advanced analytics and communication tools.
