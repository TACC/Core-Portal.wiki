
## Testing Steps (production build):
1. Stop all running containers.
2. `npm ci && npm run build`
3. set `_DEBUG = False` in `settings_custom.py`
4. Tweak the nginx conf to prevent Django from trying to serve static files. In `server/conf/nginx/nginx.conf` line 83 should read:
> location ~ ^/(auth|workbench|tickets|googledrive-privacy-policy|public-data|accounts|api|login|webhooks|search) {
5. Restart all containers.
5. Shell into the Django container (`docker exec -it core_portal_django /bin/bash`) and run `python manage.py collectstatic`
6. Navigate to the the dev portal and check that the UI renders correctly. In your network tab, the index and vendor bundle hashes should match the ones in `client/dist/`: 
![image](https://user-images.githubusercontent.com/12601812/138536825-191b9050-cfc7-45e5-ae71-fca836ba5b46.png)

