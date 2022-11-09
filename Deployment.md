## Environment

|                          | Staging        | Dev             |
| ------------------------ | -------------- | --------------- |
| KO Exchange Dex          | 18.212.170.243 | 159.223.84.201  |
| KO Exchange Docs         | 18.212.170.243 |                 |
| KO Exchange Landing page | 18.212.170.243 |                 |
| KO Exchange Faucet       | 35.240.157.159 |                 |
| Proxy                    | 54.226.250.111 | 159.223.86.120  |
| Sisu Landing page        | 18.212.183.4   | 143.110.153.236 |
| Sisu Admin               | 18.212.183.4   | 143.110.153.236 |
| Leaderboard Backend      | 164.92.105.211 | 64.227.110.148  |

#### KO Exchange Dex (docker)
https://github.com/pairswap/pairswap-frontend

```bash
docker rm -vf $(docker ps -aq)
docker rmi -f $(docker images -aq)
docker pull devsisunetwork/ko-exchange
docker run -p 3000:3000 devsisunetwork/ko-exchange
```

#### KO Exchange Docs (static build)
https://github.com/pairswap/docs

```bash
cd docs
yarn build
```

#### KO Exchange Landing page (static build)
https://github.com/pairswap/landing-page

```bash
cd landing-page
yarn build
```

#### KO Exchange Faucet (static build + pm2)
https://github.com/pairswap/faucet

```bash
cd code/faucet
yarn build                                # build static files
pm2 start yarn --name faucet -- start     # run server
pm2 restart faucet                        # restart server
```

#### KO Exchange Backend (screen)
https://github.com/pairswap/pairswap-be

```bash
screen -R proxy
go run cmd/server/main.go
```

#### Sisu Website Landing page (static build)
https://github.com/visopsys/sisu-website

```bash
cd code/sisu-website
yarn build
```

#### Sisu Website Admin (static build)
https://github.com/sisu-network/sisu-admin

```bash
cd code/sisu-admin
yarn build
```

#### Sisu Website Backend (pm2)
https://github.com/sisu-network/sisu-website-backend

```bash
cd code/sisu-website-backend
pm2 start src/index.js          # run server
pm2 restart index               # restart server
```
