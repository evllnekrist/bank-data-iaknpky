## Desc
Proyek ini adalah clone dari proyek Mandatling - Bank Data Dinas Lingkungan Hidup. Mandatling sendiri hasil clone dari proyek Bank Data Kabupaten Katingan. 

## Instruction
- git clone
- untuk proyek baru, pastikan git init ulang dan setup remote
- composer install
- copy .env.example .env
- php artisan key:generate
- npm install
- npm run dev
- psql -U postgres -p 5433 -d bank_data_iaknpky -f "D:\wamp64\www\bank-data-iaknpky\bankdata-241022-ori.sql"
- - postgres is superadmin uname, if password is unknown: ALTER USER postgres WITH PASSWORD 'new_password';
- php artisan storage:link
- php artisan optimize:clear

## Author
Evelline Krst @2026 