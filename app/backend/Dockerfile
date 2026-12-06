# import image - basis image of python
FROM python:3.11-slim
# creating the folder in the container
WORKDIR /app
#copy the dependences
COPY requirements.txt .
#install inpendences
RUN pip install --no-cache-dir --trusted-host pypi.org --trusted-host files.pythonhosted.org -r requirements.txt
# copy the code
COPY app.py .
# the server listening on port 5000
EXPOSE 5000
# run the server when the container starts
CMD ["python", "app.py"]