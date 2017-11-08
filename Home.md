# Ethereum based Energy Trading Platform
Ethereum based programming language called solidity would be used. It is planned to create following solidity based script:
1. Agents’ Detail
2. Bilateral Trading
3. Merit Order based Energy Trading
4. Stable Token
5. Dynamic Grid Fee

![Energy TRade UML](Energy-Trading/Energy TRade UML-2.jpg)

![Energy Trading Cellular Approach](Energy-Trading/SLD.PNG)
## Agents' Detail
As shown in Figure 1, OliDetails.sol script will supposed to hold Agents’ following associated details:
1.	GPS coordinates
2.	Local Transformer ID
3.	Agent Type
4.	Peak Power
5.	Ethereum’s Payment Address

These details would be static and entered into the system by Utility Operator. Based on Agents’ Transformer id (Figure 2), they will be clustered with Agents connected to common Local Transformer.
## Bilateral Trading
As shown in Figure 1, OliBilateral.sol script will supposed to facilitate Long Term P2P Energy Trading contract between Power Producers and Consumers.
## Merit Order Based Energy Trading
As shown in Figure 1, ChildAuction.sol & ParentAuction.sol scripts will supposed to facilitate energy trading based on Merit Order Affect and Calculate Locational Market Clearing Price. ChildAuction.sol will gather bids from Agents clustered together, arrange them in Merit Order Affect, calculate Market Clearing Price and then forward Bid Losers to ParentAuction.sol. ParentAuction.sol will be collecting bids of bid losers from several ChildAuction.sol scripts arrange them in Merit Order Affect and calculate Market Clearing Price.
As shown in Figure 2, there will be a local trading of Agents connected to common local transformer having their own Local Market Clearing Price. The bid losers of this level would forwarded to higher level i.e at Substation level after the payment of additional grid fee in order enable them to successfully buy/sell energy at higher hierarchy.
The benefit of this kind of Multilayer Energy Trading would be that Market players would be promoted towards local resource utilization and in case of any disconnection from the main grid, it enables to sustain the local grid.
![Merit Order Affect](Energy-Trading/Merit Order.PNG)