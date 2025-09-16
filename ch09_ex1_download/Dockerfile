# Sử dụng Tomcat 9 với JDK 17 làm base image
FROM tomcat:9.0-jdk17

# Xóa app mặc định của Tomcat để tránh conflict
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy WAR file vào thư mục webapps của Tomcat
COPY dist/ch09_ex1_download.war /usr/local/tomcat/webapps/

# Mở cổng 8080
EXPOSE 8080

# Khởi động Tomcat
CMD ["catalina.sh", "run"]
