# Bridge Swap  
The Bridge Swap module facilitates the retrieval of swapping and bridging routes from multiple providers based on input tokens and chains. It serves as a centralized component within our project, streamlining the process of interacting with different providers for seamless token swaps and bridges.
## Get Quote API
The Get Quote API is designed to fetch the best route against a given request. It provides essential functionality for obtaining accurate quotes related to token swaps within the Bridge Swap module. 

**API Details:** 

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
]  
```  

## Get Transaction Request API
The Get Transaction Request API is used to retrieve transaction details for a selected route obtained from the Get Quote API. This API allows users to obtain specific transaction information for a chosen route before proceeding with the transaction. 

**API Details:** 

**Type:** POST  
**Path:** /advanced/stepTransaction  
**Parameters:**    
```
 {
                "type": "lifi",
                "id": "2dab645b-52b5-45fb-bcc0-d08efc96c499",
                "tool": "across",
                "toolDetails": {
                    "key": "across",
                    "name": "Across",
                    "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/bridges/acrossv2.png"
                },
                "action": {
                    "fromToken": {
                        "address": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
                        "chainId": 1,
                        "symbol": "USDC",
                        "decimals": 6,
                        "name": "USD Coin",
                        "coinKey": "USDC",
                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48/logo.png",
                        "priceUSD": "1"
                    },
                    "fromAmount": "1000000000",
                    "toToken": {
                        "address": "0x8f3Cf7ad23Cd3CaDbD9735AFf958023239c6A063",
                        "chainId": 137,
                        "symbol": "DAI",
                        "decimals": 18,
                        "name": "(PoS) DAI Stablecoin",
                        "coinKey": "DAI",
                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0x6B175474E89094C44Da98b954EedeAC495271d0F/logo.png",
                        "priceUSD": "1.00005"
                    },
                    "fromChainId": 1,
                    "toChainId": 137,
                    "slippage": 0.05,
                    "fromAddress": "0xc7a97DbB138807200dEBE2a7783C97B755F3C14C",
                    "toAddress": "0xc7a97DbB138807200dEBE2a7783C97B755F3C14C"
                },
                "estimate": {
                    "tool": "across",
                    "approvalAddress": "0x1231DEB6f5749EF6cE6943a275A1D3E7486F4EaE",
                    "toAmountMin": "950989549975327964362",
                    "toAmount": "1001041631552976804592",
                    "fromAmount": "1000000000",
                    "feeCosts": [
                        {
                            "name": "Relayer fee",
                            "description": "The fee taken by the relayer",
                            "token": {
                                "address": "0x6B175474E89094C44Da98b954EedeAC495271d0F",
                                "chainId": 1,
                                "symbol": "DAI",
                                "decimals": 18,
                                "name": "DAI Stablecoin",
                                "coinKey": "DAI",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0x6B175474E89094C44Da98b954EedeAC495271d0F/logo.png",
                                "priceUSD": "1.00005"
                            },
                            "amount": "215390917301210638",
                            "amountUSD": "0.22",
                            "percentage": "0.0002",
                            "included": true
                        }
                    ],
                    "gasCosts": [
                        {
                            "type": "SEND",
                            "price": "57784904563",
                            "estimate": "506000",
                            "limit": "749000",
                            "amount": "29239161708878000",
                            "amountUSD": "111.07",
                            "token": {
                                "address": "0x0000000000000000000000000000000000000000",
                                "chainId": 1,
                                "symbol": "ETH",
                                "decimals": 18,
                                "name": "ETH",
                                "coinKey": "ETH",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                                "priceUSD": "3798.66"
                            }
                        }
                    ],
                    "executionDuration": 150,
                    "fromAmountUSD": "1000.00",
                    "toAmountUSD": "1001.09"
                },
                "includedSteps": [
                    {
                        "id": "691f38c2-f5fe-4b77-8f3b-4cb132b91d51",
                        "type": "swap",
                        "action": {
                            "fromChainId": 1,
                            "fromAmount": "1000000000",
                            "fromToken": {
                                "address": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48",
                                "chainId": 1,
                                "symbol": "USDC",
                                "decimals": 6,
                                "name": "USD Coin",
                                "coinKey": "USDC",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48/logo.png",
                                "priceUSD": "1"
                            },
                            "toChainId": 1,
                            "toToken": {
                                "address": "0x6B175474E89094C44Da98b954EedeAC495271d0F",
                                "chainId": 1,
                                "symbol": "DAI",
                                "decimals": 18,
                                "name": "DAI Stablecoin",
                                "coinKey": "DAI",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0x6B175474E89094C44Da98b954EedeAC495271d0F/logo.png",
                                "priceUSD": "1.00005"
                            },
                            "slippage": 0.05,
                            "fromAddress": "0xc7a97DbB138807200dEBE2a7783C97B755F3C14C"
                        },
                        "estimate": {
                            "tool": "dodo",
                            "fromAmount": "1000000000",
                            "toAmount": "1001268358834346500000",
                            "toAmountMin": "951204940892629175000",
                            "approvalAddress": "0xCB859eA579b28e02B87A1FDE08d087ab9dbE5149",
                            "executionDuration": 30,
                            "feeCosts": [],
                            "gasCosts": [
                                {
                                    "type": "SEND",
                                    "price": "57784904563",
                                    "estimate": "420000",
                                    "limit": "546000",
                                    "amount": "24269659916460000",
                                    "amountUSD": "92.19",
                                    "token": {
                                        "address": "0x0000000000000000000000000000000000000000",
                                        "chainId": 1,
                                        "symbol": "ETH",
                                        "decimals": 18,
                                        "name": "ETH",
                                        "coinKey": "ETH",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                                        "priceUSD": "3798.66"
                                    }
                                }
                            ]
                        },
                        "tool": "dodo",
                        "toolDetails": {
                            "key": "dodo",
                            "name": "DODO",
                            "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/dodo.png"
                        }
                    },
                    {
                        "id": "a3b66a3a-3b90-43ad-9a7d-33ac27bbf8a2",
                        "type": "cross",
                        "action": {
                            "fromChainId": 1,
                            "fromAmount": "951204940892629175000",
                            "fromToken": {
                                "address": "0x6B175474E89094C44Da98b954EedeAC495271d0F",
                                "chainId": 1,
                                "symbol": "DAI",
                                "decimals": 18,
                                "name": "DAI Stablecoin",
                                "coinKey": "DAI",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0x6B175474E89094C44Da98b954EedeAC495271d0F/logo.png",
                                "priceUSD": "1.00005"
                            },
                            "toChainId": 137,
                            "toToken": {
                                "address": "0x8f3Cf7ad23Cd3CaDbD9735AFf958023239c6A063",
                                "chainId": 137,
                                "symbol": "DAI",
                                "decimals": 18,
                                "name": "(PoS) DAI Stablecoin",
                                "coinKey": "DAI",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0x6B175474E89094C44Da98b954EedeAC495271d0F/logo.png",
                                "priceUSD": "1.00005"
                            },
                            "slippage": 0.05,
                            "fromAddress": "0xc7a97DbB138807200dEBE2a7783C97B755F3C14C",
                            "destinationGasConsumption": "0",
                            "destinationCallData": "0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
                        },
                        "estimate": {
                            "fromAmount": "1001268358834346500000",
                            "toAmount": "1001041631552976804592",
                            "toAmountMin": "950989549975327964362",
                            "approvalAddress": "0x5c7bcd6e7de5423a257d81b442095a1a6ced35c5",
                            "executionDuration": 120,
                            "feeCosts": [
                                {
                                    "name": "Relayer fee",
                                    "description": "The fee taken by the relayer",
                                    "token": {
                                        "address": "0x6B175474E89094C44Da98b954EedeAC495271d0F",
                                        "chainId": 1,
                                        "symbol": "DAI",
                                        "decimals": 18,
                                        "name": "DAI Stablecoin",
                                        "coinKey": "DAI",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0x6B175474E89094C44Da98b954EedeAC495271d0F/logo.png",
                                        "priceUSD": "1.00005"
                                    },
                                    "amount": "215390917301210638",
                                    "amountUSD": "0.22",
                                    "percentage": "0.0002",
                                    "included": true
                                }
                            ],
                            "gasCosts": [
                                {
                                    "type": "SEND",
                                    "price": "57784904563",
                                    "estimate": "86000",
                                    "limit": "111800",
                                    "amount": "4969501792418000",
                                    "amountUSD": "18.88",
                                    "token": {
                                        "address": "0x0000000000000000000000000000000000000000",
                                        "chainId": 1,
                                        "symbol": "ETH",
                                        "decimals": 18,
                                        "name": "ETH",
                                        "coinKey": "ETH",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                                        "priceUSD": "3798.66"
                                    }
                                }
                            ],
                            "tool": "across"
                        },
                        "tool": "across",
                        "toolDetails": {
                            "key": "across",
                            "name": "Across",
                            "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/bridges/acrossv2.png"
                        }
                    }
                ],
                "integrator": "lifi-staging-api"
            }
```  
**Response:**  
```  
{
    "data": "0x3a3f73320000000000000000000000000000000000000000000000000000000000000060000000000000000000000000000000000000000000000000000000000000022000000000000000000000000000000000000000000000000000000000000007e0c03e5269aca0c7fe91615e19ff7e26f3fe3a58d87c9a116d50299770324b3c430000000000000000000000000000000000000000000000000000000000000140000000000000000000000000000000000000000000000000000000000000018000000000000000000000000000000000000000000000000000000000000000000000000000000000000000006b175474e89094c44da98b954eedeac495271d0f000000000000000000000000c7a97dbb138807200debe2a7783c97b755f3c14c000000000000000000000000000000000000000000000033909ece0ac5990ad800000000000000000000000000000000000000000000000000000000000000890000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000066163726f7373000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000106c6966692d73746167696e672d617069000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000002000000000000000000000000050f9bde1c76bba997a5d6e7fefff695ec8536194000000000000000000000000cb859ea579b28e02b87a1fde08d087ab9dbe5149000000000000000000000000a0b86991c6218b36c1d19d4a2e9eb0ce3606eb480000000000000000000000006b175474e89094c44da98b954eedeac495271d0f000000000000000000000000000000000000000000000000000000003b9aca0000000000000000000000000000000000000000000000000000000000000000e000000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000000000000464301a3720000000000000000000000000a0b86991c6218b36c1d19d4a2e9eb0ce3606eb480000000000000000000000006b175474e89094c44da98b954eedeac495271d0f000000000000000000000000000000000000000000000000000000003b9aca0000000000000000000000000000000000000000000000003389892eca6b2e0000000000000000000000000000000000000000000000000000000000000000016000000000000000000000000000000000000000000000000000000000000001c00000000000000000000000000000000000000000000000000000000000000220000000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000002a000000000000000000000000000000000000000000000000000000000000004000000000000000000000000000000000000000000000000000000000065fbdc11000000000000000000000000000000000000000000000000000000000000000200000000000000000000000012e599006a5f19819cde6fabcebbd8586688c8ac000000000000000000000000e6aafa1c45d9d0c64686c1f1d17b9fe9c7dab05b0000000000000000000000000000000000000000000000000000000000000002000000000000000000000000bebc44782c7db0a1a60cb6fe97d0b483032ff1c70000000000000000000000003058ef90929cb8180174d74c507176cca6835d73000000000000000000000000000000000000000000000000000000000000000300000000000000000000000012e599006a5f19819cde6fabcebbd8586688c8ac0000000000000000000000003058ef90929cb8180174d74c507176cca6835d7300000000000000000000000050f9bde1c76bba997a5d6e7fefff695ec853619400000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000010000000000000000000000000000000000000000000000000000000000000000a00000000000000000000000000000000000000000000000000000000000000001000000000000000000000000a0b86991c6218b36c1d19d4a2e9eb0ce3606eb48000000000000000000000000dac17f958d2ee523a2206206994597c13d831ec7000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000001000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000080426325e3b40000000000000000000000000000000000000000000000000000000065fbd76c0000000000000000000000000000000000000000000000000000000000000080ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff0000000000000000000000000000000000000000000000000000000000000000d00dfeeddeadbeef8932eb23bad9bddb5cf81426f78279a53c6c3b71",
    "to": "0x1231DEB6f5749EF6cE6943a275A1D3E7486F4EaE",
    "value": "0x0",
    "from": "0xc7a97DbB138807200dEBE2a7783C97B755F3C14C",
    "chainId": 1,
    "gasPrice": "0x6a9cd68c8",
    "gasLimit": "0xad08f"
}
```  

## Get Gas Price List API
The Get Gas Price List API provides a list of gas prices for supported chains. It allows users to fetch current gas prices for different blockchain networks to optimize transaction fees when interacting with these chains. 

**API Details:** 

**Type:** GET  
**Path:** /gas/prices  
**Parameters:**    
```
```  
**Response:**  
```  
{
    "1": {
        "standard": 27313824482,
        "fast": 30287847252,
        "fastest": 36691565118,
        "lastUpdated": 1711004403
    },
    "5": {
        "standard": 1050000006,
        "fast": 1500000013,
        "fastest": 5368000000,
        "lastUpdated": 1711004403
    },
    "10": {
        "standard": 8459773,
        "fast": 12736598,
        "fastest": 19072424,
        "lastUpdated": 1711004403
    },
    "56": {
        "standard": 1000000000,
        "fast": 3000000000,
        "fastest": 3000000000,
        "lastUpdated": 1711004404
    },
    "100": {
        "standard": 273640000000,
        "fast": 296000000000,
        "fastest": 296000000000,
        "lastUpdated": 1711004403
    },
    "122": {
        "standard": 10000000000,
        "fast": 10000010000,
        "fastest": 11000000000,
        "lastUpdated": 1711004403
    },
    "137": {
        "standard": 99790109594,
        "fast": 108586524153,
        "fastest": 126850192295,
        "lastUpdated": 1711004404
    },
    "250": {
        "standard": 316522881502,
        "fast": 351805140796,
        "fastest": 10000000000000,
        "lastUpdated": 1711004404
    },
    "288": {
        "standard": 200000000,
        "fast": 300000000,
        "fastest": 400000000,
        "lastUpdated": 1711004403
    },
    "324": {
        "standard": 40000000,
        "fast": 50000000,
        "fastest": 60000000,
        "lastUpdated": 1711004404
    },
    "1088": {
        "standard": 16000000000,
        "fast": 17000000000,
        "fastest": 18000000000,
        "lastUpdated": 1711004404
    },
    "1101": {
        "standard": 4010000000,
        "fast": 4060000000,
        "fastest": 4110000000,
        "lastUpdated": 1711004403
    },
    "1284": {
        "standard": 153000000000,
        "fast": 180000000000,
        "fastest": 207000000000,
        "lastUpdated": 1711004403
    },
    "1285": {
        "standard": 3300000000,
        "fast": 3300000000,
        "fastest": 3700000000,
        "lastUpdated": 1711004404
    },
    "8453": {
        "standard": 112305530,
        "fast": 121566020,
        "fastest": 200624270,
        "lastUpdated": 1711004404
    },
    "9001": {
        "standard": 29000000000,
        "fast": 30000000000,
        "fastest": 31000000000,
        "lastUpdated": 1711004403
    },
    "42161": {
        "standard": 10000000,
        "fast": 10000000,
        "fastest": 10000000,
        "lastUpdated": 1711004404
    },
    "43114": {
        "standard": 26250000000,
        "fast": 26500000000,
        "fastest": 30175628159,
        "lastUpdated": 1711004404
    },
    "59144": {
        "standard": 939000000,
        "fast": 940000000,
        "fastest": 941000000,
        "lastUpdated": 1711004404
    },
    "80001": {
        "standard": 1500000000,
        "fast": 2000000000,
        "fastest": 5000000000,
        "lastUpdated": 0
    },
    "1313161554": {
        "standard": 70000000,
        "fast": 80000000,
        "fastest": 105000001,
        "lastUpdated": 1711004404
    },
    "1151111081099710": {
        "standard": 1000000000,
        "fast": 1000000000,
        "fastest": 1000000000,
        "lastUpdated": 0
    }
}
```  

## Get Wallet Balance API
The Get Wallet Balance API is used to fetch the assets held by a wallet address on a specific blockchain network. It provides information about the token balances associated with the provided wallet address. 

**API Details:** 

**Type:** POST  
**Path:** /advanced/stepTransaction  
**Parameters:**   
``` 
chainId:"1"
walletAddress:"0xfD45742D17Eef5Fa754364253807989C675b6e17"
```  
**Response:**  
```  
{
    "tokens": [
        {
            "contract_decimals": 18,
            "contract_name": "Ether",
            "contract_ticker_symbol": "ETH",
            "contract_address": "0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee",
            "supports_erc": null,
            "logo_url": "https://www.datocms-assets.com/86369/1669619533-ethereum.png",
            "contract_display_name": "Ether",
            "logo_urls": {
                "token_logo_url": "https://logos.covalenthq.com/tokens/1/0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee.png",
                "protocol_logo_url": null,
                "chain_logo_url": "https://www.datocms-assets.com/86369/1669653891-eth.svg"
            },
            "last_transferred_at": "2024-02-14T18:13:59Z",
            "native_token": true,
            "type": "cryptocurrency",
            "is_spam": false,
            "balance": "77214982621368919",
            "balance_24h": "77214982621368919",
            "quote_rate": 3511.891,
            "quote_rate_24h": 3517.012,
            "quote": 271.17062,
            "pretty_quote": "$271.17",
            "quote_24h": 271.566,
            "pretty_quote_24h": "$271.57",
            "protocol_metadata": null,
            "nft_data": null
        },
        {
            "contract_decimals": 6,
            "contract_name": "USD Coin",
            "contract_ticker_symbol": "USDC",
            "contract_address": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48",
            "supports_erc": [
                "erc20"
            ],
            "logo_url": "https://logos.covalenthq.com/tokens/1/0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48.png",
            "contract_display_name": "USD Coin",
            "logo_urls": {
                "token_logo_url": "https://logos.covalenthq.com/tokens/1/0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48.png",
                "protocol_logo_url": null,
                "chain_logo_url": "https://www.datocms-assets.com/86369/1669653891-eth.svg"
            },
            "last_transferred_at": "2024-01-01T13:07:23Z",
            "native_token": false,
            "type": "stablecoin",
            "is_spam": false,
            "balance": "1662486",
            "balance_24h": "1662486",
            "quote_rate": 1.001,
            "quote_rate_24h": 1.001,
            "quote": 1.6641486,
            "pretty_quote": "$1.66",
            "quote_24h": 1.6641486,
            "pretty_quote_24h": "$1.66",
            "protocol_metadata": null,
            "nft_data": null
        },
        {
            "contract_decimals": 6,
            "contract_name": "Tether USD",
            "contract_ticker_symbol": "USDT",
            "contract_address": "0xdac17f958d2ee523a2206206994597c13d831ec7",
            "supports_erc": [
                "erc20"
            ],
            "logo_url": "https://logos.covalenthq.com/tokens/1/0xdac17f958d2ee523a2206206994597c13d831ec7.png",
            "contract_display_name": "Tether USD",
            "logo_urls": {
                "token_logo_url": "https://logos.covalenthq.com/tokens/1/0xdac17f958d2ee523a2206206994597c13d831ec7.png",
                "protocol_logo_url": null,
                "chain_logo_url": "https://www.datocms-assets.com/86369/1669653891-eth.svg"
            },
            "last_transferred_at": "2024-01-01T12:35:47Z",
            "native_token": false,
            "type": "stablecoin",
            "is_spam": false,
            "balance": "347200",
            "balance_24h": "347200",
            "quote_rate": 1.001,
            "quote_rate_24h": 1.001,
            "quote": 0.3475472,
            "pretty_quote": "$0.35",
            "quote_24h": 0.3475472,
            "pretty_quote_24h": "$0.35",
            "protocol_metadata": null,
            "nft_data": null
        },
        {
            "contract_decimals": 4,
            "contract_name": "Gold Standard",
            "contract_ticker_symbol": "AUS",
            "contract_address": "0x171f9cfc136f2b2aaa148fcc6b660a2029bab048",
            "supports_erc": [
                "erc20"
            ],
            "logo_url": "https://logos.covalenthq.com/tokens/1/0x171f9cfc136f2b2aaa148fcc6b660a2029bab048.png",
            "contract_display_name": "Gold Standard",
            "logo_urls": {
                "token_logo_url": "https://logos.covalenthq.com/tokens/1/0x171f9cfc136f2b2aaa148fcc6b660a2029bab048.png",
                "protocol_logo_url": null,
                "chain_logo_url": "https://www.datocms-assets.com/86369/1669653891-eth.svg"
            },
            "last_transferred_at": "2024-01-11T05:29:23Z",
            "native_token": false,
            "type": "cryptocurrency",
            "is_spam": false,
            "balance": "1936",
            "balance_24h": "1936",
            "quote_rate": null,
            "quote_rate_24h": null,
            "quote": null,
            "pretty_quote": null,
            "quote_24h": null,
            "pretty_quote_24h": null,
            "protocol_metadata": null,
            "nft_data": null
        },
        {
            "contract_decimals": 4,
            "contract_name": "Silver Standard",
            "contract_ticker_symbol": "AGS",
            "contract_address": "0x843c9af34f698618f90c898e3967278a260c8d9a",
            "supports_erc": [
                "erc20"
            ],
            "logo_url": "https://logos.covalenthq.com/tokens/1/0x843c9af34f698618f90c898e3967278a260c8d9a.png",
            "contract_display_name": "Silver Standard",
            "logo_urls": {
                "token_logo_url": "https://logos.covalenthq.com/tokens/1/0x843c9af34f698618f90c898e3967278a260c8d9a.png",
                "protocol_logo_url": null,
                "chain_logo_url": "https://www.datocms-assets.com/86369/1669653891-eth.svg"
            },
            "last_transferred_at": "2023-11-06T04:59:23Z",
            "native_token": false,
            "type": "cryptocurrency",
            "is_spam": false,
            "balance": "54009",
            "balance_24h": "54009",
            "quote_rate": null,
            "quote_rate_24h": null,
            "quote": null,
            "pretty_quote": null,
            "quote_24h": null,
            "pretty_quote_24h": null,
            "protocol_metadata": null,
            "nft_data": null
        }
    ]
}
``` 
## Get Profile API
The Get Profile API is used to retrieve the profile information associated with a user's wallet. It provides details about the total worth of the wallet in USD across all supported blockchain networks, as well as the net worth of the wallet on each individual chain, along with a list of tokens held. 

**API Details:** 
 
**Type:** GET  
**Path:** /profile  
**Parameters:**    
``` 
walletAddress:"0xfD45742D17Eef5Fa754364253807989C675b6e17"
```  
**Response:**  
```  
{
    "1": {
        "tokens": [
            {
                "chainId": 1,
                "address": "0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee",
                "name": "Ethereum",
                "symbol": "ETH",
                "decimals": 18,
                "chainAgnosticId": null,
                "icon": "https://assets.polygon.technology/tokenAssets/eth.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/eth.svg",
                "amount": 0.07721498262136892,
                "balanceInUsd": 271.9550295415924
            },
            {
                "chainId": 1,
                "address": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48",
                "name": "USDCoin",
                "symbol": "USDC",
                "decimals": 6,
                "chainAgnosticId": "USDC",
                "icon": "https://assets.polygon.technology/tokenAssets/usdc.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/usdc.svg",
                "amount": 1.662486,
                "balanceInUsd": 1.662486
            },
            {
                "chainId": 1,
                "address": "0xdac17f958d2ee523a2206206994597c13d831ec7",
                "name": "Tether USD",
                "symbol": "USDT",
                "decimals": 6,
                "chainAgnosticId": "USDT",
                "icon": "https://assets.polygon.technology/tokenAssets/usdt.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/usdt.svg",
                "amount": 0.3472,
                "balanceInUsd": 0.3472
            }
        ],
        "netWorth": 273.9647155415924
    },
    "10": {
        "tokens": [
            {
                "chainId": 10,
                "address": "0x4200000000000000000000000000000000000042",
                "name": "Optimism",
                "symbol": "OP",
                "decimals": 18,
                "chainAgnosticId": null,
                "icon": "https://optimistic.etherscan.io/token/images/optimism_32.png",
                "logoURI": "https://optimistic.etherscan.io/token/images/optimism_32.png",
                "amount": 0.01964002048387097,
                "balanceInUsd": 0.06740455030064517
            },
            {
                "chainId": 10,
                "address": "0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee",
                "name": "Ethereum",
                "symbol": "ETH",
                "decimals": 18,
                "chainAgnosticId": null,
                "icon": "https://assets.polygon.technology/tokenAssets/eth.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/eth.svg",
                "amount": 0.001825903778547724,
                "balanceInUsd": 6.430924403234012
            },
            {
                "chainId": 10,
                "address": "0x94b008aa00579c1307b0ef2c499ad98a8ce58e58",
                "name": "Tether USD",
                "symbol": "USDT",
                "decimals": 6,
                "chainAgnosticId": "USDT",
                "icon": "https://assets.polygon.technology/tokenAssets/usdt.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/usdt.svg",
                "amount": 4.951092,
                "balanceInUsd": 4.951092
            }
        ],
        "netWorth": 11.449420953534656
    },
    "56": {
        "tokens": [
            {
                "chainId": 56,
                "address": "0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee",
                "name": "BNB",
                "symbol": "BNB",
                "decimals": 18,
                "chainAgnosticId": null,
                "icon": "https://assets.polygon.technology/tokenAssets/bnb.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/bnb.svg",
                "amount": 0.001400736744459127,
                "balanceInUsd": 0.7736128965973312
            },
            {
                "chainId": 56,
                "address": "0x55d398326f99059ff775485246999027b3197955",
                "name": "Tether USD",
                "symbol": "USDT",
                "decimals": 18,
                "chainAgnosticId": "USDT",
                "icon": "https://assets.polygon.technology/tokenAssets/usdt.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/usdt.svg",
                "amount": 0.8192682331199157,
                "balanceInUsd": 0.8192682331199157
            },
            {
                "chainId": 56,
                "address": "0x8ac76a51cc950d9822d68b83fe1ad97b32cd580d",
                "name": "Binance-Peg USD Coin",
                "symbol": "USDC",
                "decimals": 18,
                "chainAgnosticId": "USDC",
                "icon": "https://assets.polygon.technology/tokenAssets/usdc.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/usdc.svg",
                "amount": 0.6946772456301054,
                "balanceInUsd": 0.6946772456301054
            }
        ],
        "netWorth": 2.287558375347352
    },
    "137": {
        "tokens": [
            {
                "chainId": 137,
                "address": "0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee",
                "name": "MATIC",
                "symbol": "MATIC",
                "decimals": 18,
                "chainAgnosticId": null,
                "icon": "https://assets.polygon.technology/tokenAssets/matic.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/matic.svg",
                "amount": 1.9657456191925675,
                "balanceInUsd": 1.9559168910966047
            },
            {
                "chainId": 137,
                "address": "0xc2132d05d31c914a87c6611c10748aeb04b58e8f",
                "name": "Tether USD",
                "symbol": "USDT",
                "decimals": 6,
                "chainAgnosticId": "USDT",
                "icon": "https://assets.polygon.technology/tokenAssets/usdt.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/usdt.svg",
                "amount": 0.017704,
                "balanceInUsd": 0.017704
            },
            {
                "chainId": 137,
                "address": "0x7ceb23fd6bc0add59e62ac25578270cff1b9f619",
                "name": "Wrapped Ether",
                "symbol": "WETH",
                "decimals": 18,
                "chainAgnosticId": "ETH",
                "icon": "https://assets.polygon.technology/tokenAssets/weth.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/weth.svg",
                "amount": 0.001097905853575235,
                "balanceInUsd": 1.7680895447146299
            }
        ],
        "netWorth": 3.7417104358112345
    },
    "250": {
        "tokens": [
            {
                "chainId": 250,
                "address": "0x049d68029688eabf473097a2fc38ef61633a3c7a",
                "name": "Frapped USDT",
                "symbol": "FUSDT",
                "decimals": 6,
                "chainAgnosticId": "USDT",
                "icon": "https://assets.coingecko.com/coins/images/28472/small/fUSDT-200x200.png?1696527466",
                "logoURI": "https://assets.coingecko.com/coins/images/28472/small/fUSDT-200x200.png?1696527466",
                "amount": 48.605715,
                "balanceInUsd": null
            },
            {
                "chainId": 250,
                "address": "0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee",
                "name": "FTM",
                "symbol": "FTM",
                "decimals": 18,
                "chainAgnosticId": null,
                "icon": "https://assets.polygon.technology/tokenAssets/ftm.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/ftm.svg",
                "amount": 7.6531780052039595,
                "balanceInUsd": 8.188900465568237
            }
        ],
        "netWorth": 8.188900465568237
    },
    "42161": {
        "tokens": [
            {
                "chainId": 42161,
                "address": "0x912ce59144191c1204e64559fe8253a0e49e6548",
                "name": "Arbitrum",
                "symbol": "ARB",
                "decimals": 18,
                "chainAgnosticId": null,
                "icon": "https://assets.coingecko.com/coins/images/16547/small/photo_2023-03-29_21.47.00.jpeg?1696516109",
                "logoURI": "https://assets.coingecko.com/coins/images/16547/small/photo_2023-03-29_21.47.00.jpeg?1696516109",
                "amount": 0.9317049943659761,
                "balanceInUsd": 1.6276886251573603
            },
            {
                "chainId": 42161,
                "address": "0xaf88d065e77c8cc2239327c5edb3a432268e5831",
                "name": "USD Coin",
                "symbol": "USDC",
                "decimals": 6,
                "chainAgnosticId": null,
                "icon": "https://assets.polygon.technology/tokenAssets/usdc.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/usdc.svg",
                "amount": 0.96053,
                "balanceInUsd": 0.96053
            },
            {
                "chainId": 42161,
                "address": "0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee",
                "name": "Ethereum",
                "symbol": "ETH",
                "decimals": 18,
                "chainAgnosticId": null,
                "icon": "https://assets.polygon.technology/tokenAssets/eth.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/eth.svg",
                "amount": 0.001134435971662434,
                "balanceInUsd": 3.9955402139936758
            }
        ],
        "netWorth": 6.583758839151036
    },
    "43114": {
        "tokens": [
            {
                "chainId": 43114,
                "address": "0xeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee",
                "name": "Avalanche",
                "symbol": "AVAX",
                "decimals": 18,
                "chainAgnosticId": null,
                "icon": "https://assets.coingecko.com/coins/images/22943/small/AVAX_wh_small.png?1696522240",
                "logoURI": "https://assets.coingecko.com/coins/images/22943/small/AVAX_wh_small.png?1696522240",
                "amount": 0.05504627263306199,
                "balanceInUsd": 3.0302973084500624
            },
            {
                "chainId": 43114,
                "address": "0x9702230a8ea53601f5cd2dc00fdbc13d4df4a8c7",
                "name": "Tether Token",
                "symbol": "USDT",
                "decimals": 6,
                "chainAgnosticId": null,
                "icon": "https://assets.polygon.technology/tokenAssets/usdt.svg",
                "logoURI": "https://assets.polygon.technology/tokenAssets/usdt.svg",
                "amount": 4.948074,
                "balanceInUsd": 4.948074
            }
        ],
        "netWorth": 7.978371308450063
    },
    "totalWorth": 314.19443591945503
}
``` 
## Get Gas Suggestion API
The Get Gas Suggestion API is used to fetch the suggested gas price for a transfer operation, based on the selected chain and token to transfer. 

**API Details:** 

**Type:** GET  
**Path:** /gas/suggestion  
**Parameters:**    
``` 
chain:"137"
fromToken:"USDT"
```  
**Response:**  
```  
{
  "available": true,
  "recommended": {
    "token": {
      "address": "0x0000000000000000000000000000000000000000",
      "chainId": 137,
      "symbol": "MATIC",
      "decimals": 18,
      "name": "MATIC",
      "coinKey": "MATIC",
      "logoURI": "https://static.debank.com/image/matic_token/logo_url/matic/6f5a6b6f0732a7a235131bd7804d357c.png",
      "priceUSD": "0.990837"
    },
    "amount": "320536247863975080",
    "amountUsd": "0.32"
  },
  "limit": {
    "token": {
      "address": "0x0000000000000000000000000000000000000000",
      "chainId": 137,
      "symbol": "MATIC",
      "decimals": 18,
      "name": "MATIC",
      "coinKey": "MATIC",
      "logoURI": "https://static.debank.com/image/matic_token/logo_url/matic/6f5a6b6f0732a7a235131bd7804d357c.png",
      "priceUSD": "0.990837"
    },
    "amount": "5046238685071308399",
    "amountUsd": "5.00"
  },
  "serviceFee": {
    "token": {
      "address": "0x0000000000000000000000000000000000000000",
      "chainId": 137,
      "symbol": "MATIC",
      "decimals": 18,
      "name": "MATIC",
      "coinKey": "MATIC",
      "logoURI": "https://static.debank.com/image/matic_token/logo_url/matic/6f5a6b6f0732a7a235131bd7804d357c.png",
      "priceUSD": "0.990837"
    },
    "amount": "2664385621957500",
    "amountUsd": "0.01"
  },
  "fromToken": {
    "address": "0xc2132D05D31c914a87C6611C10748AEb04B58e8F",
    "chainId": 137,
    "symbol": "USDT",
    "decimals": 6,
    "name": "USDT",
    "coinKey": "USDT",
    "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
    "priceUSD": "1.000075"
  },
  "fromAmount": "319976"
}
``` 
## Check Transaction Status API
The Check Transaction Status API is used to retrieve the status of a transaction based on its transaction hash. 

**API Details:** 

**Type:** GET  
**Path:** /status  
**Parameters:**    
``` 
txHash:"0x730764b8b9b0e24d6bffb409245fd378893db42cf0e18bdf97e4ff17e0085eb6" 
fromChain:"137" 
toChain:"137"
```  
**Response:**  
```  
{
    "transactionId": "0xf58b7a9f519099b18243b592a56b2443cf0e210d4ad34c959eedbd336fae69d6",
    "sending": {
        "txHash": "0x730764b8b9b0e24d6bffb409245fd378893db42cf0e18bdf97e4ff17e0085eb6",
        "txLink": "https://polygonscan.com/tx/0x730764b8b9b0e24d6bffb409245fd378893db42cf0e18bdf97e4ff17e0085eb6",
        "amount": "1000000000000000000",
        "token": {
            "address": "0x0000000000000000000000000000000000000000",
            "chainId": 137,
            "symbol": "MATIC",
            "decimals": 18,
            "name": "MATIC",
            "coinKey": "MATIC",
            "logoURI": "https://static.debank.com/image/matic_token/logo_url/matic/6f5a6b6f0732a7a235131bd7804d357c.png",
            "priceUSD": "1.005588"
        },
        "chainId": 137,
        "gasPrice": "148000000000",
        "gasUsed": "349048",
        "gasToken": {
            "address": "0x0000000000000000000000000000000000000000",
            "chainId": 137,
            "symbol": "MATIC",
            "decimals": 18,
            "name": "MATIC",
            "coinKey": "MATIC",
            "logoURI": "https://static.debank.com/image/matic_token/logo_url/matic/6f5a6b6f0732a7a235131bd7804d357c.png",
            "priceUSD": "1.005588"
        },
        "gasAmount": "51659104000000000",
        "gasAmountUSD": "0.05",
        "amountUSD": "1.01",
        "value": "1000000000000000000",
        "timestamp": 1708432568
    },
    "receiving": {
        "txHash": "0x730764b8b9b0e24d6bffb409245fd378893db42cf0e18bdf97e4ff17e0085eb6",
        "txLink": "https://polygonscan.com/tx/0x730764b8b9b0e24d6bffb409245fd378893db42cf0e18bdf97e4ff17e0085eb6",
        "amount": "987176",
        "token": {
            "address": "0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359",
            "chainId": 137,
            "symbol": "USDC",
            "decimals": 6,
            "name": "USD Coin",
            "coinKey": "USDC",
            "logoURI": "https://static.debank.com/image/coin/logo_url/usdc/e87790bfe0b3f2ea855dc29069b38818.png",
            "priceUSD": "0.9997671388746044"
        },
        "chainId": 137,
        "gasPrice": "148000000000",
        "gasUsed": "349048",
        "gasToken": {
            "address": "0x0000000000000000000000000000000000000000",
            "chainId": 137,
            "symbol": "MATIC",
            "decimals": 18,
            "name": "MATIC",
            "coinKey": "MATIC",
            "logoURI": "https://static.debank.com/image/matic_token/logo_url/matic/6f5a6b6f0732a7a235131bd7804d357c.png",
            "priceUSD": "1.005588"
        },
        "gasAmount": "51659104000000000",
        "gasAmountUSD": "0.05",
        "amountUSD": "1.01",
        "value": "1000000000000000000",
        "timestamp": 1708432568
    },
    "lifiExplorerLink": "https://explorer.li.fi/tx/0x730764b8b9b0e24d6bffb409245fd378893db42cf0e18bdf97e4ff17e0085eb6",
    "fromAddress": "0xc7a97dbb138807200debe2a7783c97b755f3c14c",
    "toAddress": "0xc7a97dbb138807200debe2a7783c97b755f3c14c",
    "tool": "enso",
    "status": "DONE",
    "substatus": "COMPLETED",
    "substatusMessage": "The transfer is complete.",
    "metadata": {
        "integrator": "lifi-api"
    }
}
``` 
## Add Transaction API
The Add Transaction API is used to store transaction information executed through Ponder, enabling the maintenance of transaction history. 

**API Details:** 

**Type:** POST  
**Path:** /add/tx  
**Parameters:**    
``` 
hash:"0x84472470bce4878d9c12ab3fbfe8cbdec468d8aab2fb1777fef01c1e81a38c61"
fromChainId:"1"
toChainId:"100"
```  
**Response:**  
```  
{
    "message": "transaction saved successfully",
    "data": {},
    "status": 200
}
``` 
## Transaction Listing API
The Transaction Listing API is used to retrieve a list of transactions that have been added to the database for history maintenance purposes. 

**API Details:** 

**Type:** GET  
**Path:** /tx  
**Parameters:**    
``` 
id:"8"
hash:"0x024cb45a87d3649789ec9e762dacb1082e43d2807cc9f4d1beec782be5664548"
walletAddress:"0xc7a97dbb138807200debe2a7783c97b755f3c14c"
toTokenAddress:"0x0000000000000000000000000000000000000000"
toTokenSymbol:"USDT"
status:"Failed"
fromChainId:"137"
toChainId:"250"
fromTokenAddress:"0x0000000000000000000000000000000000000000"
fromTokenSymbol:"USDC"
```  
**Response:**  
```  
{
    "message": "transactions",
    "data": [
        {
            "id": 1,
            "hash": "0x84472470bce4878d9c12ab3fbfe8cbdec468d8aab2fb1777fef01c1e81a38c61",
            "tx": {
                "tool": "odos",
                "status": "DONE",
                "sending": {
                    "token": {
                        "name": "MATIC",
                        "symbol": "MATIC",
                        "address": "0x0000000000000000000000000000000000000000",
                        "chainId": 137,
                        "coinKey": "MATIC",
                        "logoURI": "https://static.debank.com/image/matic_token/logo_url/matic/6f5a6b6f0732a7a235131bd7804d357c.png",
                        "decimals": 18,
                        "priceUSD": "1.005588"
                    },
                    "value": "20000000000000000",
                    "amount": "20000000000000000",
                    "txHash": "0x84472470bce4878d9c12ab3fbfe8cbdec468d8aab2fb1777fef01c1e81a38c61",
                    "txLink": "https://polygonscan.com/tx/0x84472470bce4878d9c12ab3fbfe8cbdec468d8aab2fb1777fef01c1e81a38c61",
                    "chainId": 137,
                    "gasUsed": "333359",
                    "gasPrice": "155000000000",
                    "gasToken": {
                        "name": "MATIC",
                        "symbol": "MATIC",
                        "address": "0x0000000000000000000000000000000000000000",
                        "chainId": 137,
                        "coinKey": "MATIC",
                        "logoURI": "https://static.debank.com/image/matic_token/logo_url/matic/6f5a6b6f0732a7a235131bd7804d357c.png",
                        "decimals": 18,
                        "priceUSD": "1.005588"
                    },
                    "amountUSD": "0.02",
                    "gasAmount": "51670645000000000",
                    "timestamp": 1708436372,
                    "gasAmountUSD": "0.05"
                },
                "metadata": {
                    "integrator": "lifi-api"
                },
                "receiving": {
                    "token": {
                        "name": "USD Coin",
                        "symbol": "USDC",
                        "address": "0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359",
                        "chainId": 137,
                        "coinKey": "USDC",
                        "logoURI": "https://static.debank.com/image/coin/logo_url/usdc/e87790bfe0b3f2ea855dc29069b38818.png",
                        "decimals": 6,
                        "priceUSD": "0.9997671388746044"
                    },
                    "value": "20000000000000000",
                    "amount": "19698",
                    "txHash": "0x84472470bce4878d9c12ab3fbfe8cbdec468d8aab2fb1777fef01c1e81a38c61",
                    "txLink": "https://polygonscan.com/tx/0x84472470bce4878d9c12ab3fbfe8cbdec468d8aab2fb1777fef01c1e81a38c61",
                    "chainId": 137,
                    "gasUsed": "333359",
                    "gasPrice": "155000000000",
                    "gasToken": {
                        "name": "MATIC",
                        "symbol": "MATIC",
                        "address": "0x0000000000000000000000000000000000000000",
                        "chainId": 137,
                        "coinKey": "MATIC",
                        "logoURI": "https://static.debank.com/image/matic_token/logo_url/matic/6f5a6b6f0732a7a235131bd7804d357c.png",
                        "decimals": 18,
                        "priceUSD": "1.005588"
                    },
                    "amountUSD": "0.02",
                    "gasAmount": "51670645000000000",
                    "timestamp": 1708436372,
                    "gasAmountUSD": "0.05"
                },
                "substatus": "COMPLETED",
                "toAddress": "0xc7a97dbb138807200debe2a7783c97b755f3c14c",
                "fromAddress": "0xc7a97dbb138807200debe2a7783c97b755f3c14c",
                "transactionId": "0x70dc691273e5d778cf0c3ea381431337b663a11336927385a7ebeef99d003939",
                "lifiExplorerLink": "https://explorer.li.fi/tx/0x84472470bce4878d9c12ab3fbfe8cbdec468d8aab2fb1777fef01c1e81a38c61",
                "substatusMessage": "The transfer is complete."
            },
            "walletAddress": "0xc7a97dbb138807200debe2a7783c97b755f3c14c",
            "fromChainId": "137",
            "formTokenAddress": "0x0000000000000000000000000000000000000000",
            "fromTokenSymbol": "MATIC",
            "toChainId": "137",
            "toTokenAddress": "0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359",
            "toTokenSymbol": "USDC",
            "status": "Done",
            "createdAt": "1711006523342"
        }
    ],
    "status": 200
}
``` 

# Supported Chains  
The Supported Chains Module facilitates the functionality related to supported blockchain networks within our application. It provides a centralized mechanism for fetching and storing information about the chains that our application supports. This module integrates with various providers to gather data about supported chains and maintains a curated list within our system. 

## Chain Listing API
The Chain Listing API is a component of our application that facilitates the retrieval of a list of supported blockchain networks. It exposes endpoints that allow clients to query and retrieve information about the chains supported by our platform. 

**API Details:** 

**Type:** GET  
**Path:** /chains  
**Parameters:**    
``` 
search:"arb"
isForSwing:"false"
type:"EVM"
```  
**Response:**  
```  
{
    "chains": [
        {
            "id": 1,
            "key": "eth",
            "coin": "ETH",
            "name": "Ethereum",
            "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/chains/ethereum.svg",
            "mainnet": true,
            "metamask": {
                "chainId": "0x1",
                "rpcUrls": [
                    "https://mainnet.infura.io/v3/9aa3d95b3bc440fa88ea12eaa4456161"
                ],
                "chainName": "Ethereum Mainnet",
                "nativeCurrency": {
                    "name": "ETH",
                    "symbol": "ETH",
                    "decimals": 18
                },
                "blockExplorerUrls": [
                    "https://etherscan.io/"
                ]
            },
            "chainType": "EVM",
            "nativeToken": {
                "name": "ETH",
                "symbol": "ETH",
                "address": "0x0000000000000000000000000000000000000000",
                "chainId": 1,
                "coinKey": "ETH",
                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                "decimals": 18,
                "priceUSD": "3353.85"
            },
            "tokenlistUrl": "https://gateway.ipfs.io/ipns/tokens.uniswap.org",
            "multicallAddress": "0xcA11bde05977b3631167028862bE2a173976CA11",
            "customLogo": {
                "key": "1.svg",
                "url": "https://chain-logos.s3.eu-west-1.wasabisys.com/1.svg?AWSAccessKeyId=IO2HV2W9DHA61ZW57DCS&Expires=1711429396&Signature=qgYQ7PAzTfjChtQkyJjHPS1ZroI%3D&response-content-disposition=inline&response-content-type=image%2Fsvg%2Bxml",
                "color": "#000000",
                "mimeType": "image/svg+xml"
            }
        },
        {
            "id": 137,
            "key": "pol",
            "coin": "MATIC",
            "name": "Polygon",
            "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/chains/polygon.svg",
            "mainnet": true,
            "metamask": {
                "chainId": "0x89",
                "rpcUrls": [
                    "https://polygon-rpc.com/",
                    "https://rpc-mainnet.maticvigil.com/"
                ],
                "chainName": "Matic(Polygon) Mainnet",
                "nativeCurrency": {
                    "name": "MATIC",
                    "symbol": "MATIC",
                    "decimals": 18
                },
                "blockExplorerUrls": [
                    "https://polygonscan.com/",
                    "https://explorer-mainnet.maticvigil.com/"
                ]
            },
            "chainType": "EVM",
            "faucetUrls": [
                "https://stakely.io/faucet/polygon-matic"
            ],
            "nativeToken": {
                "name": "MATIC",
                "symbol": "MATIC",
                "address": "0x0000000000000000000000000000000000000000",
                "chainId": 137,
                "coinKey": "MATIC",
                "logoURI": "https://static.debank.com/image/matic_token/logo_url/matic/6f5a6b6f0732a7a235131bd7804d357c.png",
                "decimals": 18,
                "priceUSD": "0.966457"
            },
            "tokenlistUrl": "https://unpkg.com/quickswap-default-token-list@1.0.71/build/quickswap-default.tokenlist.json",
            "multicallAddress": "0xcA11bde05977b3631167028862bE2a173976CA11",
            "customLogo": {
                "key": "137.svg",
                "url": "https://chain-logos.s3.eu-west-1.wasabisys.com/137.svg?AWSAccessKeyId=IO2HV2W9DHA61ZW57DCS&Expires=1711530702&Signature=2QVFIJNgiRIPbCoOSgYnYfkSFF8%3D&response-content-disposition=inline&response-content-type=image%2Fsvg%2Bxml",
                "color": "#7342dc",
                "mimeType": "image/svg+xml"
            }
        },
        {
            "id": 5,
            "key": "gor",
            "coin": "ETH",
            "name": "Goerli",
            "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/chains/ethereum_goerli.png",
            "mainnet": false,
            "metamask": {
                "chainId": "0x5",
                "rpcUrls": [
                    "https://rpc.ankr.com/eth_goerli"
                ],
                "chainName": "Ethereum Testnet Görli",
                "nativeCurrency": {
                    "name": "ETH",
                    "symbol": "ETH",
                    "decimals": 18
                },
                "blockExplorerUrls": [
                    "https://goerli.etherscan.io/"
                ]
            },
            "chainType": "EVM",
            "faucetUrls": [
                "https://goerli-faucet.slock.it/"
            ],
            "nativeToken": {
                "name": "ETH",
                "symbol": "ETH",
                "address": "0x0000000000000000000000000000000000000000",
                "chainId": 5,
                "coinKey": "ETH",
                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                "decimals": 18,
                "priceUSD": "1.000000000000000000"
            },
            "tokenlistUrl": "https://raw.githubusercontent.com/compound-finance/token-list/master/compound.tokenlist.json",
            "multicallAddress": "0xcA11bde05977b3631167028862bE2a173976CA11",
            "customLogo": null
        }
]
}
``` 

# Supported Tokens  
The Supported Tokens Module is a component of our application responsible for managing and providing information about the tokens supported by our platform. It interacts with various token providers to fetch and store data about supported tokens in our system. 

## Token Listing API 
The Token Listing API is a component of our application responsible for providing a list of supported tokens to clients. It enables users and applications to query the system for information about available tokens. 

**API Details:** 

**Type:** GET  
**Path:** /tokens  
**Parameters:**    
``` 
chains:"1"
isWhiteListed:"false"
walletAddress:"0x9B7559aa169972Dc81eefb647C9470deC97F8b76"
isForSwing:"false"
search:"arb"
```  
**Response:**  
```  
{
    "tokens": {
        "1": [
            {
                "id": 240,
                "chainId": "1",
                "name": "ETH",
                "address": "0x0000000000000000000000000000000000000000",
                "symbol": "ETH",
                "decimals": 18,
                "coinKey": "ETH",
                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2/logo.png",
                "customLogo": {
                    "key": "1-0x0000000000000000000000000000000000000000.svg",
                    "url": "https://token-logos.s3.eu-west-1.wasabisys.com/1-0x0000000000000000000000000000000000000000.svg?AWSAccessKeyId=IO2HV2W9DHA61ZW57DCS&Expires=1711430389&Signature=1g7EsuMjr3U9s995gOCZtR%2BbXsY%3D&response-content-disposition=inline&response-content-type=image%2Fsvg%2Bxml",
                    "color": "#000000",
                    "mimeType": "image/svg+xml"
                },
                "logoExpiredAt": 1711343989410,
                "priceUSD": "3353.85",
                "isWhiteListed": true,
                "priority": 1,
                "createdAt": "2024-02-19T14:58:05.291Z",
                "updatedAt": "2024-03-19T05:19:49.411Z",
                "deletedAt": null
            },
            {
                "id": 243,
                "chainId": "1",
                "name": "DAI Stablecoin",
                "address": "0x6B175474E89094C44Da98b954EedeAC495271d0F",
                "symbol": "DAI",
                "decimals": 18,
                "coinKey": "DAI",
                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0x6B175474E89094C44Da98b954EedeAC495271d0F/logo.png",
                "customLogo": {
                    "key": "1-0x6B175474E89094C44Da98b954EedeAC495271d0F.svg",
                    "url": "https://token-logos.s3.eu-west-1.wasabisys.com/1-0x6B175474E89094C44Da98b954EedeAC495271d0F.svg?AWSAccessKeyId=IO2HV2W9DHA61ZW57DCS&Expires=1711430570&Signature=mDFgviaIdQ4mUINAlnNYm8cXTdg%3D&response-content-disposition=inline&response-content-type=image%2Fsvg%2Bxml",
                    "color": "#F5AC37",
                    "mimeType": "image/svg+xml"
                },
                "logoExpiredAt": 1711344170605,
                "priceUSD": "0.99985",
                "isWhiteListed": true,
                "priority": 2,
                "createdAt": "2024-02-14T12:02:52.997Z",
                "updatedAt": "2024-03-19T05:22:50.605Z",
                "deletedAt": null
            }
]
}
``` 
## Get Token Price API
The Get Token Price API is a component of our application responsible for fetching the price of tokens in USD based on a list of token symbols. It enables users and applications to obtain real-time pricing data for supported tokens. 

**API Details:** 

**Type:** GET  
**Path:** /token/price  
**Parameters:**    
``` 
symbols:"bnb,usdt,eth"
```  
**Response:**  
```  
{
    "BNB": {
        "USD": 553.53
    },
    "USDT": {
        "USD": 1
    },
    "ETH": {
        "USD": 3574.24
    }
}
``` 

# Supported Tools  
The Supported Tools Module is a crucial component of our application responsible for managing and providing support for various tools such as bridges and exchanges. These tools facilitate interoperability, liquidity provision, and seamless asset transfers across different blockchain networks. The module fetches data from different providers and maintains a comprehensive list of supported tools within our application. 

## Bridge Listing API
The Bridge Listing API is a crucial component of our application responsible for providing access to the list of supported bridges. Bridges facilitate cross-chain interoperability and asset transfers between different blockchain networks, enabling users to seamlessly exchange digital assets across various ecosystems. The API allows developers and users to retrieve information about supported bridges programmatically. 

**API Details:** 

**Type:** GET  
**Path:** /bridges  
**Parameters:**    
``` 
fromChainId:"1"
toChainId:"137"
key:"hop"
name:"Hop"
pageNumber:"0"
pageSize:"10"
```  
**Response:**  
```  
{
    "message": "bridges",
    "data": {
        "bridges": [
            {
                "id": 307497,
                "key": "cbridge",
                "name": "Celer cBridge",
                "logoUri": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/bridges/cbridge.svg",
                "fromChainId": "8453",
                "toChainId": "324",
                "createdAt": "2024-03-16T06:00:00.335Z",
                "updatedAt": "2024-03-16T06:00:00.335Z"
            },
            {
                "id": 307493,
                "key": "cbridge",
                "name": "Celer cBridge",
                "logoUri": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/bridges/cbridge.svg",
                "fromChainId": "8453",
                "toChainId": "43114",
                "createdAt": "2024-03-16T06:00:00.335Z",
                "updatedAt": "2024-03-16T06:00:00.335Z"
            },
            {
                "id": 307492,
                "key": "cbridge",
                "name": "Celer cBridge",
                "logoUri": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/bridges/cbridge.svg",
                "fromChainId": "8453",
                "toChainId": "56",
                "createdAt": "2024-03-16T06:00:00.335Z",
                "updatedAt": "2024-03-16T06:00:00.335Z"
            }
        ]
    },
    "status": 200
}
``` 
## Exchange Listing API
The Exchange Listing API serves as a vital component of our application, providing access to the list of supported exchanges. Exchanges play a crucial role in facilitating the trading of digital assets, allowing users to buy, sell, and trade cryptocurrencies and tokens. This API enables developers and users to programmatically retrieve information about supported exchanges. 

**API Details:** 

**Type:** GET  
**Path:** /exchanges  
**Parameters:**    
``` 
chainId:"1"
name:"sushiswap"
pageNumber:"0"
pageSize:"10"
```  
**Response:**  
```  
{
    "message": "exchanges",
    "data": {
        "exchanges": [
            {
                "id": 56,
                "key": "0x",
                "name": "0x",
                "logoUri": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/zerox.png",
                "chainId": "10",
                "createdAt": "2024-03-07T17:30:00.278Z",
                "updatedAt": "2024-03-07T17:30:00.278Z"
            },
            {
                "id": 18,
                "key": "propeller",
                "name": "PropellerSwap (Solver)",
                "logoUri": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/propeller.png",
                "chainId": "1",
                "createdAt": "2024-03-07T17:30:00.268Z",
                "updatedAt": "2024-03-07T17:30:00.268Z"
            }
        ]
    },
    "status": 200
}
```