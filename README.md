# Kevin Francis Veluz - Personal Portfolio Website

A modern, responsive personal portfolio website showcasing my skills, projects, and experience as a Computer Science student and developer.

## 🌟 Features

- **Modern Design**: Clean, professional layout with smooth animations
- **Responsive**: Fully responsive design that works on all devices
- **Dynamic Content**: Projects loaded dynamically from backend
- **Contact Form**: Functional contact form with email notifications
- **Interactive Elements**: Smooth scrolling, hover effects, and animations
- **SEO Optimized**: Proper meta tags and semantic HTML structure
- **Performance Optimized**: Fast loading with optimized assets

## 🛠️ Technologies Used

### Frontend
- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6+)**: Interactive functionality and animations
- **Font Awesome**: Icons and visual elements

### Backend
- **PHP**: Server-side processing and API endpoints
- **MySQL**: Database for storing projects and contact submissions
- **PDO**: Secure database connections

## 📁 Project Structure

```
portfolio/
├── index.html              # Main HTML file
├── css/
│   └── style.css           # Main stylesheet
├── js/
│   └── main.js             # Main JavaScript file
├── backend/
│   ├── config.php          # Configuration settings
│   ├── contact.php         # Contact form handler
│   └── projects.php        # Projects API endpoint
├── uploads/                # File upload directory
├── logs/                   # Application logs
└── README.md               # This file
```

## 🚀 Quick Start

### Prerequisites
- Web server (Apache/Nginx) with PHP support
- MySQL database
- PHP 7.4 or higher

### Installation

1. **Clone or Download the Project**
   ```bash
   # If using git
   git clone <repository-url>
   cd portfolio
   
   # Or download and extract the ZIP file
   ```

2. **Set Up Web Server**
   - Place the `portfolio` folder in your web server's document root
   - Ensure the web server can access the files

3. **Configure Database**
   - Create a MySQL database named `portfolio_db`
   - Update database credentials in `backend/config.php`:
   ```php
   define('DB_HOST', 'localhost');
   define('DB_NAME', 'portfolio_db');
   define('DB_USER', 'your_username');
   define('DB_PASS', 'your_password');
   ```

4. **Set Permissions**
   ```bash
   # Make sure uploads and logs directories are writable
   chmod 755 uploads/
   chmod 755 logs/
   ```

5. **Access the Website**
   - Open your browser and navigate to `http://localhost/portfolio`
   - The website should load with all features working

## 📝 Configuration

### Email Settings
Update the email configuration in `backend/config.php`:
```php
define('ADMIN_EMAIL', 'your-email@example.com');
define('ENABLE_EMAIL_NOTIFICATIONS', true);
```

### Security Settings
Change the default admin credentials in `backend/config.php`:
```php
define('ADMIN_USERNAME', 'your_admin_username');
define('ADMIN_PASSWORD', 'your_secure_password');
```

## 🎨 Customization

### Adding Your Information
1. **Personal Details**: Update the content in `index.html`
2. **Profile Photo**: Replace the placeholder in the hero section
3. **About Section**: Modify the about content and statistics
4. **Skills**: Update skill levels and add/remove skills as needed
5. **Projects**: Add your projects through the backend or modify the default projects

### Styling
- **Colors**: Modify the CSS variables in `css/style.css`
- **Fonts**: Change the Google Fonts import in `index.html`
- **Layout**: Adjust grid layouts and spacing in the CSS

### Adding Projects
Projects can be added in two ways:

1. **Through the Database** (Recommended):
   - Use the projects API endpoint
   - Projects are stored in the `projects` table

2. **Directly in Code**:
   - Modify the `getDefaultProjects()` function in `backend/projects.php`

## 📱 Responsive Design

The website is fully responsive and optimized for:
- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## 🔧 Backend Features

### Contact Form
- Form validation and sanitization
- Email notifications
- Database storage
- File logging
- CSRF protection

### Projects API
- Dynamic project loading
- Featured project highlighting
- Sortable project list
- Admin management functions

### Security Features
- Input sanitization
- SQL injection prevention
- XSS protection
- CORS configuration
- Error logging

## 📊 Database Schema

### Contacts Table
```sql
CREATE TABLE contacts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    subject VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    ip_address VARCHAR(45),
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Projects Table
```sql
CREATE TABLE projects (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    technologies JSON NOT NULL,
    image_icon VARCHAR(100) DEFAULT 'fas fa-code',
    demo_link VARCHAR(255),
    code_link VARCHAR(255),
    featured BOOLEAN DEFAULT FALSE,
    sort_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

## 🚀 Deployment

### Local Development
1. Use XAMPP, WAMP, or similar local server
2. Configure virtual host if needed
3. Enable error reporting for debugging

### Production Deployment
1. **Upload Files**: Upload all files to your web server
2. **Database Setup**: Create and configure the database
3. **Configuration**: Update all configuration files
4. **Security**: 
   - Disable debug mode
   - Set secure admin credentials
   - Configure SSL certificate
   - Set proper file permissions

### Recommended Hosting
- **Shared Hosting**: cPanel with PHP/MySQL support
- **VPS**: DigitalOcean, AWS, or similar
- **Cloud**: Netlify (frontend) + Heroku (backend)

## 🔍 SEO Optimization

The website includes:
- Semantic HTML structure
- Meta tags for social sharing
- Open Graph tags
- Structured data markup
- Fast loading times
- Mobile-friendly design

## 📈 Performance

### Optimization Features
- Minified CSS and JavaScript (for production)
- Optimized images and assets
- Lazy loading for images
- Efficient database queries
- Caching strategies

### Performance Tips
1. Compress images before uploading
2. Use CDN for external resources
3. Enable server-side caching
4. Optimize database queries
5. Use browser caching headers

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Check database credentials in `config.php`
   - Ensure MySQL service is running
   - Verify database exists

2. **Contact Form Not Working**
   - Check PHP mail configuration
   - Verify file permissions for logs directory
   - Check browser console for JavaScript errors

3. **Images Not Loading**
   - Ensure image paths are correct
   - Check file permissions
   - Verify image files exist

4. **Styling Issues**
   - Clear browser cache
   - Check CSS file paths
   - Verify Font Awesome is loading

### Debug Mode
Enable debug mode in `backend/config.php`:
```php
define('DEBUG_MODE', true);
```

## 📞 Support

For questions or issues:
- Email: 210157veluz@gmail.com
- Check the logs in the `logs/` directory
- Review browser console for JavaScript errors

## 📄 License

This project is for personal use. Feel free to modify and use for your own portfolio.

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- Unsplash for placeholder images
- Modern CSS techniques and best practices

---

**Created by Kevin Francis Veluz**  
*Computer Science Student & Developer* 