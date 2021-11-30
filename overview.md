This section explains the Hpdex Subgraph and how to interact with it. The Hpdex subgraph indexes data from the Hpdex contracts over time. It organizes data about pairs, tokens, Hpdex as a whole, and more. The subgraph updates any time a transaction is made on Hpdex. The subgraph runs on [The Graph](https://thegraph.com/) protocol's hosted service and can be openly queried.

## Resources

[Subgraph Explorer](https://info.hpdex.org/subgraphs/name/davekaj/uniswap/graphql) - sandbox for querying data and endpoints for developers.

[Hpdex Subgraph](https://github.com/hpdex-project/hpdex-subgragh) - source code for deployed subgraph.

## Usage

The subgraph provides a snapshot of the current state of hpdex and also tracks historical data. It is currently used to power [hpdex.info](https://info.hpdex.org/). **It is not intended to be used as a data source for structuring transactions (contracts should be referenced directly for the most reliable live data).**

## Making Queries

To learn more about querying a subgraph refer to [The Graph's documentation](https://thegraph.com/docs/about/introduction).

## Version

hpdex是fork uniswap v2版本的去中心化交易所。然后部署到我们的主网HPB上，所以我们自己搭建了graph节点，来提供查询服务。
Hpdex is a decentralized exchange fork form uniswap v2.      deployed on main network HPB,  we set our own graph node for providing query services.

