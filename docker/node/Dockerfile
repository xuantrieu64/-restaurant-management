FROM node:20

# 2. Thiết lập thư mục làm việc trong container
WORKDIR /app

# 3. Copy package.json & package-lock.json để cài dependencies trước
COPY package*.json ./

# 4. Cài dependencies
RUN npm install

# 5. Copy toàn bộ code frontend vào container
COPY . .

# 6. Expose port Vite (mặc định 5173)
EXPOSE 5173

# 7. Chạy dev server (có thể override bằng docker-compose)
CMD ["npm", "run", "dev"]
