# אימג' בסיס של nginx, שרת שמגיש אתרים
FROM nginx:1.30-alpine
# מעתיקים את קבצי האתר לתיקייה שממנה nginx מגיש
COPY index.html app.js style.css /usr/share/nginx/html/
# מחליפים את הגדרות ברירת המחדל של nginx בהגדרות שלנו
COPY nginx.conf /etc/nginx/conf.d/default.conf
# מתעד ש-nginx מאזין על פורט 80
EXPOSE 80