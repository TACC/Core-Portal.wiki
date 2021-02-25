Some tasks require a developer to delete their user.

### Use Cases

- Test Onboarding as a user.

### Steps

1. Login to docker shell:

    ```
    docker exec -it core_portal_cms /bin/bash
    ```

2. Enter python shell:
    ```
    root@container:/srv/www/portal/server# python manage.py shell
    ```

3. Find & Delete your user:
    ```
    from django.contrib.auth import get_user_model
    from portal.apps.onboarding.models import SetupEvent
    # Get your user model
    my_user = get_user_model().objects.get(username="my_username")
    # Inspect your user setup events, if things go wrong and we need additional debugging data
    events = SetupEvent.objects.all().filter(user=my_user)
    print(events)
    # Delete your local user to reset your onboarding state
    my_user.delete()
    ```

### Reference

- Source: [Confluence "Testing task/FP-702"](https://confluence.tacc.utexas.edu/x/FgDHCw) (and [a Slack reference](https://tacc-team.slack.com/archives/GQW4Q8HLG/p1604502630178600?thread_ts=1604501191.176800&cid=GQW4Q8HLG))