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

```bash
docker rm -vf $(docker ps -aq)
docker rmi -f $(docker images -aq)
docker pull devsisunetwork/ko-exchange
docker run -p 3000:3000 devsisunetwork/ko-exchange
```

#### KO Exchange Docs (static build)

```bash
cd docs
yarn build
```

#### KO Exchange Landing page (static build)

```bash
cd landing-page
yarn build
```

#### KO Exchange Faucet (static build + pm2)

```bash
cd code/faucet
yarn build                                # build static files
pm2 start yarn --name faucet -- start     # run server
pm2 restart faucet                        # restart server
```

#### Proxy (screen)

```bash
screen -R proxy
go run cmd/server/main.go
```

#### Sisu Landing page (static build)

```bash
cd code/sisu-website
yarn build
```

#### Sisu Admin (static build)

```bash
cd code/sisu-admin
yarn build
```

#### Leaderboard Backend (pm2)

```bash
cd code/sisu-website-backend
pm2 start src/index.js          # run server
pm2 restart index               # restart server
```
