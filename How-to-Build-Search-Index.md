Site search requires an index of content available to search.

### Steps

0. Completely shut down all of your containers and restart them.

#### CMS

1. Login to docker shell:

    ```
    docker exec -it core_portal_cms /bin/bash
    ```

3. Index all searchable content:
    ```
    python manage.py rebuild_index
    ```

#### Portal

1. Login to docker shell:

    ```
    docker exec -it core_portal_django /bin/bash
    ```

2. Enter python shell:
    ```
    python manage.py shell
    ```

3. Index all searchable content:
    ```
    from portal.libs.elasticsearch.indexes import setup_files_index, setup_projects_index, setup_allocations_index
    setup_files_index()
    setup_projects_index()
    setup_allocations_index()
    ```

4. Create a project(?):
    ```
    from portal.apps.projects.models.base import ProjectId
    ProjectId.objects.create(value=1).save()
    ```

### Reference

- Source: [instructions in Slack](https://tacc-team.slack.com/archives/GQW4Q8HLG/p1612287062066000) and [clarification in Slack](https://tacc-team.slack.com/archives/GQW4Q8HLG/p1612307516087200?thread_ts=1612293964.074900&cid=GQW4Q8HLG)