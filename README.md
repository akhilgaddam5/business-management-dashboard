# Business Management Dashboard

A comprehensive full-stack business management dashboard built with Spring Boot and React. This enterprise solution streamlines business operations with customer management, invoice generation, sales analytics, inventory tracking, and powerful reporting capabilities.

## 🚀 Features

### Backend (Spring Boot)
- **Customer Management**: Complete CRM functionality with customer profiles and history
- **Invoice Generation**: Create, manage, and track invoices with automated calculations
- **Sales Analytics**: Real-time sales metrics and performance tracking
- **Inventory Management**: Track products, stock levels, and reorder alerts
- **Reporting Tools**: Generate business reports and financial summaries
- **User Management**: Multi-role access (Admin, Manager, Staff)
- **RESTful APIs**: Well-structured backend services
- **Data Export**: Export data to CSV/PDF formats
- **Email Integration**: Automated invoice and notification emails

### Frontend (React)
- **Interactive Dashboard**: Real-time business metrics and KPIs
- **Customer Portal**: Manage customer information and interactions
- **Invoice Builder**: Intuitive invoice creation interface
- **Analytics Charts**: Visual representation of sales and revenue data
- **Inventory Dashboard**: Track stock levels and product performance
- **Report Generator**: Custom report creation tools
- **Responsive Design**: Works seamlessly on all devices
- **Modern UI**: Clean interface with Material-UI components

### Database (MySQL)
- **Normalized Schema**: Efficient data organization
- **Transaction Management**: ACID-compliant operations
- **Audit Logging**: Track all business transactions
- **Optimized Queries**: Fast data retrieval with proper indexing

## 🛠️ Tech Stack

### Backend
- **Java 17+**
- **Spring Boot 3.x**
  - Spring Web
  - Spring Data JPA
  - Spring Security
  - Spring Mail
- **MySQL 8.0+**
- **Maven**
- **JWT Authentication**
- **Lombok**
- **Apache POI** (for Excel export)
- **iText** (for PDF generation)

### Frontend
- **React 18+**
- **React Router**
- **Axios**
- **Material-UI**
- **Chart.js / Recharts** for analytics
- **Redux / Context API** for state management

## 📋 Prerequisites

- JDK 17 or higher
- Node.js 16+ and npm
- MySQL 8.0+
- Maven 3.6+

## ⚙️ Installation & Setup

### Backend Setup

1. Clone the repository
```bash
git clone https://github.com/akhilgaddam5/business-management-dashboard.git
cd business-management-dashboard/backend
```

2. Configure MySQL database
```sql
CREATE DATABASE business_mgmt_db;
```

3. Update `application.properties`
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/business_mgmt_db
spring.datasource.username=your_username
spring.datasource.password=your_password
jwt.secret=your_secret_key
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your_email@gmail.com
spring.mail.password=your_app_password
```

4. Build and run
```bash
mvn clean install
mvn spring-boot:run
```

Backend will start on `http://localhost:8080`

### Frontend Setup

1. Navigate to frontend directory
```bash
cd ../frontend
```

2. Install dependencies
```bash
npm install
```

3. Update API endpoint in `.env`
```
REACT_APP_API_URL=http://localhost:8080/api
```

4. Start the development server
```bash
npm start
```

Frontend will start on `http://localhost:3000`

## 📊 Database Schema

### Key Tables
- **users**: User accounts and authentication
- **roles**: User roles and permissions
- **customers**: Customer information and profiles
- **invoices**: Invoice records and details
- **invoice_items**: Line items for each invoice
- **products**: Product catalog
- **inventory**: Stock levels and tracking
- **sales**: Sales transaction records
- **reports**: Generated business reports

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### Customers
- `GET /api/customers` - Get all customers
- `GET /api/customers/{id}` - Get customer by ID
- `POST /api/customers` - Create new customer
- `PUT /api/customers/{id}` - Update customer
- `DELETE /api/customers/{id}` - Delete customer

### Invoices
- `GET /api/invoices` - Get all invoices
- `GET /api/invoices/{id}` - Get invoice by ID
- `POST /api/invoices` - Create new invoice
- `PUT /api/invoices/{id}` - Update invoice
- `DELETE /api/invoices/{id}` - Delete invoice
- `GET /api/invoices/{id}/pdf` - Download invoice PDF

### Products & Inventory
- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get product by ID
- `POST /api/products` - Add new product
- `PUT /api/products/{id}` - Update product
- `GET /api/inventory/low-stock` - Get low stock alerts

### Analytics
- `GET /api/analytics/sales` - Get sales analytics
- `GET /api/analytics/revenue` - Get revenue data
- `GET /api/analytics/top-products` - Get best-selling products
- `GET /api/analytics/customer-stats` - Get customer statistics

### Reports
- `GET /api/reports/sales` - Generate sales report
- `GET /api/reports/inventory` - Generate inventory report
- `GET /api/reports/financial` - Generate financial report

## 🧪 Testing

### Backend Tests
```bash
mvn test
```

### Frontend Tests
```bash
npm test
```

## 🚀 Deployment

### Backend Deployment
- Package as JAR: `mvn clean package`
- Deploy to AWS/Azure/Heroku or use Docker

### Frontend Deployment
- Build for production: `npm run build`
- Deploy to Netlify/Vercel or serve with Nginx

## 👥 User Roles

### Admin
- Full system access
- User management
- System configuration
- Complete reporting access

### Manager
- Customer management
- Invoice creation and approval
- Inventory management
- View analytics and reports

### Staff
- Basic customer management
- Create invoices
- View inventory
- Limited reporting

## 📊 Key Features

### Dashboard Analytics
- Total revenue tracking
- Sales trends visualization
- Top customers analysis
- Inventory status overview
- Pending invoices summary

### Invoice Management
- Professional invoice templates
- Automated tax calculations
- Payment tracking
- Email delivery
- PDF export

### Customer Management
- Complete customer profiles
- Transaction history
- Contact information
- Custom notes
- Activity timeline

## 🤝 Contributing

Contributions are welcome! Please follow these steps:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Akhil Gaddam**
- GitHub: [@akhilgaddam5](https://github.com/akhilgaddam5)
- LinkedIn: [Connect on LinkedIn](https://www.linkedin.com/in/yourprofile)

## 🙏 Acknowledgments

- Spring Boot Documentation
- React Documentation
- Material-UI Components
- Chart.js for Data Visualization
- Best Practices in Business Management Systems
