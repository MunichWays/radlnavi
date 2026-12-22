# radlnavi.de has moved to https://radlnavi.munichways.de/
# Only a static notice page with a redirect after 10 seconds is served now.
# The build arguments from cloudbuild.yaml (BACKEND_URL, VERSION) are no longer used.
FROM ubuntu/nginx

ENV PORT 80

COPY moved /var/www/html

EXPOSE 80

CMD ["nginx","-g","daemon off;"]
