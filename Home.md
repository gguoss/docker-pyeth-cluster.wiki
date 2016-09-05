# 一键搭建以太坊私有链
step 1, git clone https://github.com/gguoss/docker-pyeth-cluster
step 2, make
step 2, cd simple，
step 3， docker-compose scale bootstrap=1 <miner>=<2> <eth>=<3>

** bootstrap**: A bootstrap node for your network, which also acts as a network bridge between the docker network and the host machine. !You can always only run one instance of this!

**eth**: Simple "member" nodes, that will connect and relay blocks.

**miner**: Same as above, but will also mine new blocks.
