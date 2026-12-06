# אימג' בסיס של Node בגרסה קטנה
FROM node:24-alpine
# תיקיית העבודה בתוך הקונטיינר
WORKDIR /app
# מעתיקים את הקוד. אין npm install כי אין חבילות חיצוניות
COPY package.json server.js ./
# מתעד שהשרת מאזין על פורט 3000
EXPOSE 3000
# מריץ את השרת כשהקונטיינר עולה
CMD ["node", "server.js"]