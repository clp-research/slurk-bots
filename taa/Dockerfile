FROM python:3.9

RUN mkdir -p /usr/src
WORKDIR /usr/src

COPY templates.py /usr/src/
COPY taa /usr/src/taa

RUN pip install --no-cache-dir -r taa/requirements.txt

ENTRYPOINT ["python", "-m", "taa"]
