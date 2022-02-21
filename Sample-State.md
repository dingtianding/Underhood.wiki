```js
const SampleState = 

{
    entities: {
        investments: {
            1: {
                id: 1,
                name: "Tesla",
                symbol: "TSLA"
            },
            2: {
                id: 2,
                name: "Bilibili",
                symbol: "BILI"
            },
            3: {
                id: 3,
                name: "Bitcoin",
                symbol: "BTC"
            },
            4: {
                id: 4,
                name: "Dogecoin",
                symbol: "DOGE"
            },
        },
        portfolio: {
            1: {
                id: 1,
                userId: 1,
                investmentId: 1,
                numShares: 10
            },
            2: {
                id: 2,
                userId: 1,
                investmentId: 2,
                numShares: 
            },
        },
        watchlist: {
            1: {
                id: 1,
                investmentId: 3
            },
            2: {
                id: 2,
                investmentId: 4
            }
        },
        transfer: {
            1: {
                id: 1,
                userId: 1,
                type: "deposit",
                amount: 1000
            },
            2: {
                id: 2,
                userId: 1,
                type: "withdrawal",
                amount: 69420
            },
        },
        order: {
            1: {
                id: 1,
                userId: 1,
                investmentId: 3,
                amount: 1
            },
            2: {
                id: 2,
                userId: 1,
                investmentId: 4,
                amount: 10000
            },
        },
    },
    session: {
        currentUser: {
            userID: 1,
            firstName: "Dean",
            lastName: "Ding",
            email: "dding@aa.com"
        }
    },
    ui: {
        modal: true/false
        loading: true/false
    },
    errors: {
        login: ['Incorrect email or password.'],
        order: ['Not Enough Buying Power.'],
        transfer: ['Transfer unsuccessful. Please contact your bank.']
        search: ['No result shown.']
    }
}
```