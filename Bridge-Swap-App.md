# Bridge Swap  
The Bridge Swap module facilitates the retrieval of swapping and bridging routes from multiple providers based on input tokens and chains. It serves as a centralized component within our project, streamlining the process of interacting with different providers for seamless token swaps and bridges.
## Get Quote API
The Get Quote API is designed to fetch the best route against a given request. It provides essential functionality for obtaining accurate quotes related to token swaps within the Bridge Swap module.
### API Details:  
**Type:** GET  
**Path:** /quote  
**Parameters:**    
```
fromChain:1
toChain:1
fromToken:"0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48"
toToken:"0xdAC17F958D2ee523a2206206994597C13D831ec7"
fromAddress:"0xc7a97DbB138807200dEBE2a7783C97B755F3C14C"
toAddress:"0xc7a97DbB138807200dEBE2a7783C97B755F3C14C"
fromAmount:"100000000000"
slippage:"0.05"
order:"FASTEST"
isForQuote:false
```  
**Response:**  
```[
    {
        "id": "0xfc5cf9dd902f7e38fa0e9481dd89f26a75a95fe00acc439a4bb322553b2ebe15",
        "fromChainId": 5,
        "fromAmountUSD": "0.20",
        "fromAmount": "200000000000000000",
        "fromToken": {
            "address": "0x0000000000000000000000000000000000000000",
            "chainId": 5,
            "symbol": "ETH",
            "decimals": 18,
            "name": "ETH",
            "coinKey": "ETH",
            "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
            "priceUSD": "1.000000000000000000"
        },
        "fromAddress": "0xea2970a25D017331E9b245278798b7A1FB1a3589",
        "toChainId": 5,
        "toAmountUSD": "3629867560409.43",
        "toAmount": "3629867560409431513",
        "toAmountMin": "3448374182388959937",
        "toToken": {
            "address": "0xD87Ba7A50B2E7E660f678A895E4B72E7CB4CCd9C",
            "chainId": 5,
            "symbol": "USDC",
            "decimals": 6,
            "name": "USD Coin",
            "coinKey": "USDC",
            "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48/logo.png",
            "priceUSD": "1.000000000000000000"
        },
        "toAddress": "0xea2970a25D017331E9b245278798b7A1FB1a3589",
        "gasCostUSD": "0.01",
        "containsSwitchChain": false,
        "steps": [
            {
                "type": "lifi",
                "id": "10906fe4-416d-4dab-9666-664c1a5dad32",
                "tool": "uniswap-gor",
                "toolDetails": {
                    "key": "uniswap-gor",
                    "name": "Uniswap",
                    "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/uniswap.png"
                },
                "action": {
                    "fromToken": {
                        "address": "0x0000000000000000000000000000000000000000",
                        "chainId": 5,
                        "symbol": "ETH",
                        "decimals": 18,
                        "name": "ETH",
                        "coinKey": "ETH",
                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                        "priceUSD": "1.000000000000000000"
                    },
                    "fromAmount": "200000000000000000",
                    "toToken": {
                        "address": "0xD87Ba7A50B2E7E660f678A895E4B72E7CB4CCd9C",
                        "chainId": 5,
                        "symbol": "USDC",
                        "decimals": 6,
                        "name": "USD Coin",
                        "coinKey": "USDC",
                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48/logo.png",
                        "priceUSD": "1.000000000000000000"
                    },
                    "fromChainId": 5,
                    "toChainId": 5,
                    "slippage": 0.05,
                    "fromAddress": "0xea2970a25D017331E9b245278798b7A1FB1a3589",
                    "toAddress": "0xea2970a25D017331E9b245278798b7A1FB1a3589"
                },
                "estimate": {
                    "tool": "uniswap-gor",
                    "approvalAddress": "0x1231DEB6f5749EF6cE6943a275A1D3E7486F4EaE",
                    "toAmountMin": "3448374182388959937",
                    "toAmount": "3629867560409431513",
                    "fromAmount": "200000000000000000",
                    "feeCosts": [
                        {
                            "name": "LP Fee",
                            "description": "Fee paid to the Liquidity Provider",
                            "token": {
                                "address": "0x0000000000000000000000000000000000000000",
                                "chainId": 5,
                                "symbol": "ETH",
                                "decimals": 18,
                                "name": "ETH",
                                "coinKey": "ETH",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                                "priceUSD": "1.000000000000000000"
                            },
                            "amount": "600000000000000",
                            "amountUSD": "0.01",
                            "percentage": "0.003",
                            "included": true
                        }
                    ],
                    "gasCosts": [
                        {
                            "type": "SEND",
                            "price": "1500000007",
                            "estimate": "700000",
                            "limit": "943000",
                            "amount": "1050000004900000",
                            "amountUSD": "0.01",
                            "token": {
                                "address": "0x0000000000000000000000000000000000000000",
                                "chainId": 5,
                                "symbol": "ETH",
                                "decimals": 18,
                                "name": "ETH",
                                "coinKey": "ETH",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                                "priceUSD": "1.000000000000000000"
                            }
                        }
                    ],
                    "executionDuration": 30,
                    "fromAmountUSD": "0.20",
                    "toAmountUSD": "3629867560409.43"
                },
                "includedSteps": [
                    {
                        "id": "eb42561b-3a51-43fe-8d37-a75174c3910c",
                        "type": "swap",
                        "action": {
                            "fromChainId": 5,
                            "fromAmount": "200000000000000000",
                            "fromToken": {
                                "address": "0x0000000000000000000000000000000000000000",
                                "chainId": 5,
                                "symbol": "ETH",
                                "decimals": 18,
                                "name": "ETH",
                                "coinKey": "ETH",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                                "priceUSD": "1.000000000000000000"
                            },
                            "toChainId": 5,
                            "toToken": {
                                "address": "0xD87Ba7A50B2E7E660f678A895E4B72E7CB4CCd9C",
                                "chainId": 5,
                                "symbol": "USDC",
                                "decimals": 6,
                                "name": "USD Coin",
                                "coinKey": "USDC",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48/logo.png",
                                "priceUSD": "1.000000000000000000"
                            },
                            "slippage": 0.05,
                            "fromAddress": "0xea2970a25D017331E9b245278798b7A1FB1a3589"
                        },
                        "estimate": {
                            "tool": "uniswap-gor",
                            "fromAmount": "200000000000000000",
                            "toAmount": "3629867560409431513",
                            "toAmountMin": "3448374182388959937",
                            "approvalAddress": "0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D",
                            "executionDuration": 30,
                            "feeCosts": [
                                {
                                    "name": "LP Fee",
                                    "description": "Fee paid to the Liquidity Provider",
                                    "token": {
                                        "address": "0x0000000000000000000000000000000000000000",
                                        "chainId": 5,
                                        "symbol": "ETH",
                                        "decimals": 18,
                                        "name": "ETH",
                                        "coinKey": "ETH",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                                        "priceUSD": "1.000000000000000000"
                                    },
                                    "amount": "600000000000000",
                                    "amountUSD": "0.01",
                                    "percentage": "0.003",
                                    "included": true
                                }
                            ],
                            "gasCosts": [
                                {
                                    "type": "SEND",
                                    "price": "1500000007",
                                    "estimate": "350000",
                                    "limit": "455000",
                                    "amount": "525000002450000",
                                    "amountUSD": "0.01",
                                    "token": {
                                        "address": "0x0000000000000000000000000000000000000000",
                                        "chainId": 5,
                                        "symbol": "ETH",
                                        "decimals": 18,
                                        "name": "ETH",
                                        "coinKey": "ETH",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                                        "priceUSD": "1.000000000000000000"
                                    }
                                },
                                {
                                    "type": "SEND",
                                    "price": "1500000007",
                                    "estimate": "350000",
                                    "limit": "455000",
                                    "amount": "525000002450000",
                                    "amountUSD": "0.01",
                                    "token": {
                                        "address": "0x0000000000000000000000000000000000000000",
                                        "chainId": 5,
                                        "symbol": "ETH",
                                        "decimals": 18,
                                        "name": "ETH",
                                        "coinKey": "ETH",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                                        "priceUSD": "1.000000000000000000"
                                    }
                                }
                            ]
                        },
                        "tool": "uniswap-gor",
                        "toolDetails": {
                            "key": "uniswap-gor",
                            "name": "Uniswap",
                            "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/uniswap.png"
                        }
                    }
                ],
                "integrator": "Ponder"
            }
        ],
        "insurance": {
            "state": "NOT_INSURABLE",
            "feeAmountUsd": "0"
        },
        "tags": [
            "RECOMMENDED",
            "CHEAPEST",
            "FASTEST"
        ]
    }
]```