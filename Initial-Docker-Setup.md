0. If you haven't yet, install [docker](https://docs.docker.com/install/).

1. Clone the ucla2019 github repo and cd to that location: 
   * `git clone https://github.com/RepoCamp/wustl2019.git`
   * `cd wustl2019`

2. To start:

    ```sh
      docker-compose run web rails db:setup
      docker-compose up
    ```

    Rails will be running on port 3000. Open a web browser and go to http://localhost:3000 and you should see a copy of the Hyrax application we'll be using for the workshops.

3. To run the test suite ("specs"), leave the processes running that you started with `docker-compose up` and open a new terminal window, then run:
    ```sh
      docker-compose run web rspec
    ```
4. To open a unix prompt on the docker instance, and in a new terminal window run:
    ```sh
      docker-compose run web bash
    ```
