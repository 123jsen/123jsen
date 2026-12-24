# Hi, I’m Joshua 👋

I’m a software engineer based in Hong Kong. I build developer tools and study how neural networks learn.

## [CloakSpec](https://github.com/123jsen/cloakspec)

Keycloak manages authentication and authorization for applications. Changes to its configuration can unintentionally grant or revoke permissions, even when users retain the same roles.

I built CloakSpec to help developers identify these changes before deployment. It compares permissions and token claims across configurations and reports who gains or loses access.

Written in Rust and available as a command-line tool and a [GitHub Action](https://github.com/marketplace/actions/cloakspec-for-keycloak).

[Documentation](https://123jsen.github.io/cloakspec/) · [Quickstart](https://github.com/123jsen/cloakspec-example)

## [Learned optimizers for neural networks](https://github.com/123jsen/L2O-with-GNN)

At the Chinese University of Hong Kong, I trained one neural network to update the weights of another. I compared [two optimizers](https://github.com/123jsen/L2O-with-GNN/blob/main/models/optim_nets.py#L16-L47). One updated each weight independently. The other used a graph to share information between connected weights.

I tested both optimizers by training a network to [classify images of clothing](https://github.com/123jsen/L2O-with-GNN/blob/main/systematic_comp.ipynb). I measured training loss, which tracks how far the network’s predictions fall from the correct answers. Over ten runs per optimizer, the network had lower average training loss with independent updates than with graph-based updates.

## [Discord Farm](https://github.com/123jsen/discord-farm-game)

In 2022, I built a multiplayer farming game that runs inside Discord. Players grow crops, build lumber mills and trade resources with each other.

If another player puts 50 units of wood up for sale and you only need 10, you can [buy those 10](https://github.com/123jsen/discord-farm-game/blob/main/tests/services/trade.service.test.js#L162-L173) and leave the other 40 for someone else.
