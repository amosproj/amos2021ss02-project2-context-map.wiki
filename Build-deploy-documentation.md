# Build and deploy documentation
## How to build
### Prerequisites
1. Clone the repository via  
`git clone https://github.com/amosproj/amos-ss2021-project2-context-map.git`

1. Install node from [https://nodejs.org/en/](https://nodejs.org/en/).   
It is required to install node with version 12.x or higher.

1. Install `yarn` by running  
`npm i -g yarn`

### Run the project
#### Windows and platforms with powershell installed

To start the project, navigate to the `/build` directory within the repository clone and run each of the scripts in the following order within a separate shell instance.
```
1. start-database.ps1
2. start-backend-dbg.ps1 
3. start-frontend-dbg.ps1
```

#### Linux and Mac

To start the project, navigate to the `/build` directory within the repository clone and run each of the scripts in the following order.
```
1. ./start-database.sh &
2. ./start-backend-dbg.sh & 
3. ./start-frontend-dbg.sh &
```

## How to deploy
> :warning: **Deployment currently is only rudimentary. There is no automatic deployment. [#151](https://github.com/amosproj/amos-ss2021-project2-context-map/issues/151) tracks the deployability to docker containers for easy setup.**

> :warning: **There is currently no common deployment system in place. Current development focuses on this issue, which is tracked by [#37](https://github.com/amosproj/amos-ss2021-project2-context-map/issues/37) and [#60](https://github.com/amosproj/amos-ss2021-project2-context-map/issues/60).**  

### Frontend
1. Make sure to have all the prerequisites from above
2. Navigate to the `/frontend` in the project directory
3. Execute `yarn install` to install the dependencies
4. Execute `yarn build` to build the frontend project. The build output is located in the `dist` folder.
5. To configure the frontend, add a `.env` file to the build output. An example is included in the project sources.

### Backend
1. Make sure to have all the prerequisites from above
2. Navigate to the `/backend` in the project directory
3. Execute `yarn install` to install the dependencies
4. Execute `yarn build` to build the frontend project. The build output is located in the `dist` folder.
5. To configure the frontend, add a `.env` file to the build output. An example is included in the project sources.
  