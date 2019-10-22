## Lesson Goals:

* Understand the Hyrax Actor Stack
  * What does the actor stack do,
  * What are the default actors in Hyrax
  * How do you customize Actor Stack behavior

* Understand workflows
  * What is mediated deposit
  * What are the default workflows installed with Hyrax
  * How do you customize customize Hyrax workflows

## Steps
### Actor Stack
1. What kinds of things seem to be happening here: https://github.com/samvera/hyrax/blob/master/app/services/hyrax/default_middleware_stack.rb
1. Compare this version:  
https://github.com/UCLALibrary/californica/blob/master/app/services/californica/ingest_middleware_stack.rb
1. To create a custom actor, begin by reading the comments here:
https://github.com/samvera/hyrax/blob/master/app/services/hyrax/curation_concern.rb

### Workflows
1. Create a second user
1. Make one user an administrator by editing `./config/rolemap.yml` and adding something that looks like this
    ```
    development:
      admin:
        - mark@curationexperts.com
    ```
1. `docker-compose run web rails hyrax:workflow:load`  
1. `docker-compose stop web`
1. `docker-compose start web`
1. Re-login with your administrator user
1. Change the workflow for your default admin set
   * localhost:3000/admin/admin_sets/admin_set%2Fdefault/edit#workflow
1. Logout and login as your non-admin user
1. Add a new work to your repository 
   * http://localhost:3000/concern/images/new?locale=en
   * Set the visibility to "Public"
1. Once you've submitted your new image, not the status badge next to the visibility
1. Check your notifications (for the depositing user)
   * http://localhost:3000/notifications
1. Log out and search for your work - does it show up?
1. Log in with your administrator account
1. Click on the [Review Submissions](http://localhost:3000/admin/workflows) link in the left dashboard navigation bar
1. Check the "Under Review" tab, the newly submitted work should appear there, click on it's title
1. Click "Review and Approve" and approve the work

### DISCUSSION
* What other options do you have beside approving a work in the workflow provided by default
* What does the default workflow look like - see [./config/workflows/mediated_deposit_workflow.json](https://github.com/RepoCamp/wustl2019/blob/master/config/workflows/mediated_deposit_workflow.json) - how does this look different than the [default workflow](https://github.com/RepoCamp/wustl2019/blob/master/config/workflows/default_workflow.json)
* What happens if you remove the `InitializeWorkflowActor` actor from the middleware stack?
* Creating your own workflow: https://github.com/samvera/hyrax/wiki/Mediated-Deposit-Workflow
