# Library Management System MERN Stack

A complete beginner-friendly Library Management System using MongoDB Atlas, Express.js, React.js with Vite, Node.js, Tailwind CSS, Axios, and React Router.

## Features

- Add a book
- Edit a book
- Delete a book
- View all books
- Search by book name, author name, or category
- Dashboard cards for total titles, total copies, categories, and library value
- Loading and error handling
- Responsive Tailwind CSS UI
- Clean frontend and backend folder structure

## Project Structure

```text
library-management-system/
  backend/
    config/
      db.js
    controllers/
      bookController.js
    models/
      Book.js
    routes/
      bookRoutes.js
    .env.example
    package.json
    server.js
  frontend/
    src/
      api/
        bookApi.js
      components/
        BookForm.jsx
        BookTable.jsx
        DashboardCards.jsx
        Footer.jsx
        Navbar.jsx
      pages/
        Dashboard.jsx
      styles/
        index.css
      utils/
        dateUtils.js
      App.jsx
      main.jsx
    .env.example
    index.html
    package.json
    postcss.config.js
    tailwind.config.js
    vite.config.js
```

## REST APIs

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/books` | Get all books |
| GET | `/books?search=query` | Search books |
| POST | `/books` | Add a book |
| PUT | `/books/:id` | Update a book |
| DELETE | `/books/:id` | Delete a book |

## Run Locally

### 1. Create MongoDB Atlas Database

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
2. Create a free cluster.
3. Create a database user.
4. Add your IP address in Network Access.
5. Copy your connection string.

### 2. Setup Backend

```bash
cd backend
npm install
copy .env.example .env
```

Update `backend/.env`:

```env
PORT=5000
MONGODB_URI=mongodb+srv://yourUsername:yourPassword@yourCluster.mongodb.net/library-management?retryWrites=true&w=majority
CLIENT_URL=http://localhost:5173
```

Start backend:

```bash
npm run dev
```

Backend runs at:

```text
http://localhost:5000
```

### 3. Setup Frontend

Open a second terminal:

```bash
cd frontend
npm install
copy .env.example .env
```

Update `frontend/.env` if needed:

```env
VITE_API_URL=http://localhost:5000
```

Start frontend:

```bash
npm run dev
```

Frontend runs at:

```text
http://localhost:5173
```

## Deploy on AWS EC2

### 1. Launch EC2 Instance

1. Open AWS Console.
2. Go to EC2.
3. Launch an Ubuntu instance.
4. Choose instance type such as `t2.micro`.
5. Allow inbound ports in Security Group:
   - `22` for SSH
   - `80` for HTTP
   - `443` for HTTPS
   - `5000` for backend testing, optional

### 2. Connect to EC2

```bash
ssh -i your-key.pem ubuntu@your-ec2-public-ip
```

### 3. Install Node.js, npm, Git, Nginx, and PM2

```bash
sudo apt update
sudo apt install -y nodejs npm git nginx
sudo npm install -g pm2
node -v
npm -v
```

For a newer Node.js version:

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### 4. Upload or Clone Project

If your project is on GitHub:

```bash
git clone your-repository-url
cd your-project-folder
```

Or upload files using SCP from your local computer:

```bash
scp -i your-key.pem -r "D:\SEMESTER 6\libary managment system" ubuntu@your-ec2-public-ip:/home/ubuntu/library-management-system
```

### 5. Configure Backend on EC2

```bash
cd backend
npm install
nano .env
```

Add:

```env
PORT=5000
MONGODB_URI=mongodb+srv://yourUsername:yourPassword@yourCluster.mongodb.net/library-management?retryWrites=true&w=majority
CLIENT_URL=http://your-ec2-public-ip
```

Start backend with PM2:

```bash
pm2 start server.js --name library-backend
pm2 save
pm2 startup
```

### 6. Build Frontend

```bash
cd ../frontend
npm install
nano .env
```

Add:

```env
VITE_API_URL=http://your-ec2-public-ip/api
```

Build:

```bash
npm run build
```

### 7. Configure Nginx

Create an Nginx config:

```bash
sudo nano /etc/nginx/sites-available/library-management
```

Paste:

```nginx
server {
    listen 80;
    server_name your-ec2-public-ip;

    root /home/ubuntu/library-management-system/frontend/dist;
    index index.html;

    location / {
        try_files $uri /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:5000/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable site:

```bash
sudo ln -s /etc/nginx/sites-available/library-management /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

Now open:

```text
http://your-ec2-public-ip
```

### 8. Optional HTTPS Setup

Point a domain to your EC2 public IP, then install Certbot:

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
```

## Notes

- Use MongoDB Atlas Network Access to allow the EC2 public IP.
- For quick testing only, Atlas can allow `0.0.0.0/0`, but a fixed EC2 IP is safer.
- Never commit your real `.env` files.
