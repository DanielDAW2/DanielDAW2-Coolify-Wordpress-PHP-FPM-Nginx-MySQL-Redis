FROM nginx:1.27-alpine

# Copy as an envsubst template: the official nginx image substitutes
# ${SERVER_NAME} (and any other env vars) into the config at startup,
# writing the result to /etc/nginx/conf.d/default.conf.
COPY nginx/default.conf /etc/nginx/templates/default.conf.template
