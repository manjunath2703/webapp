# Use Tomcat image
FROM tomcat:10.1-jdk17

# Remove default apps (optional clean-up)
RUN rm -rf /usr/local/tomcat/webapps/*

# Copy WAR file
COPY target/webapp.war /usr/local/tomcat/webapps/ROOT.war

# Expose port
EXPOSE 8080

# Start Tomcat
CMD ["catalina.sh", "run"]