# Adaptation

Help for future data engineers that may stumble across this repo.

## Disclaimer

*This repo was hastily developed/tested/pushed to GH in late 2019 to meet an urgent need. Its code is difficult to follow and poorly-documented, and contains hard-coded elements that won't be familiar outside the context of a specific project. For instance, the logic to select/join trajectories from "multi-leg" flights (a requirement that only applies to ACT-America) is crammed inside the main function of the __main__.py script. Adapting the code might be more trouble than it's worth, depending on your requirements.*

This page points to and describes the useful logic+data from the code and ancillary files so future users can avoid digging for it themselves.

## Logic

