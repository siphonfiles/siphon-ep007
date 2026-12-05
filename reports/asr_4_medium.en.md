# ASR check (medium.en)

| line | result | differences (script → heard) | heard |
|---|---|---|---|
| a1 | CHECK 0.94 | the second → two | The fear began with a warning. On December 2, America's cyber agencies said AI labs had found something new in cryptography. They did not say what. |
| a2 | OK 1.00 |  | Fear makes people want to sell, but fear alone does not move a price this fast. |
| a3 | OK 1.00 |  | Something else makes them have to. |
| a4 | BAD 0.89 | the third → three; dollars → ∅; realised → realized | On Thursday, December 3, holders sold at a loss on a scale never recorded before. Glassnode counted about $4 billion in realized losses in a single day. |
| a5 | CHECK 0.91 | point → ∅; twenty twenty two → 2022 | The old record was 3.2 billion, from June 2022, and almost all of Thursday's losses came from coins bought in the last two years. |
| a6 | OK 1.00 |  | So who was selling, start with the machines. |
| b1 | OK 1.00 |  | Most Bitcoin trading isn't Bitcoin, it's bets on Bitcoin, contracts that let you trade with borrowed money. |
| b2 | BAD 0.64 | thousand dollars → 000; a hundred thousand → 100 000 | Put down $10,000 and you can control $100,000. |
| b3 | OK 1.00 |  | But the exchange draws a line under your bet. If the price crosses it, your position is closed for you. No phone call, no second chance. That's a liquidation. |
| b4 | OK 1.00 |  | And when a bet on a rising price is liquidated, the exchange sells. |
| b5 | OK 1.00 |  | So every closed position pushes the price lower, toward the next line, where more positions are waiting. |
| b6 | CHECK 0.90 | fifty thousand → 50 000 | On Friday afternoon, as Bitcoin fell through 50,000, about a billion dollars of positions were closed in roughly five minutes. |
| b7 | BAD 0.73 | forty seven → 47; forty two thousand dollars → 42 000 | Then came the night. Between $47 and $42,000, the lines were packed close together. |
| b8 | BAD 0.63 | point three six → 36; dollars → ∅; four hundred and forty eight thousand → 448 000 | In a single hour, $2.36 billion of bets were liquidated, 448,000 traders. |
| b9 | BAD 0.62 | fifty two → 52; dollar → ∅; forty three thousand one hundred and sixty two dollars → 43 162 | The largest single order was a $52 million bet on Binance. Closed at $43,162. |
| b10 | BAD 0.87 | fifty three thousand → 53 000 | On Hyperliquid, a trading venue that runs on its own blockchain, 53,000 wallets were liquidated in two days. |
| b11 | BAD 0.82 | dollars → ∅; eight hundred thousand → 800 000 | Across those two days, one data firm counted more than $7 billion, over 800,000 positions. |
| b12 | OK 1.00 |  | None of those sales was a decision. Each one was a line being crossed. |
| c1 | OK 1.00 |  | The machines were the fast sellers, the slower ones were companies, and the people who lent them money. |
| c2 | BAD 0.72 | four hundred and fifty → 450; dollars → ∅; two hundred and fifty → 250; two hundred → 200; dot → ∅ | At the end of November, Trump Media borrowed $450 million against its Bitcoin, $250 million from Coinbase, $200 million from blockchain.com. |
| c3 | BAD 0.62 | sixty thousand dollars → 60 000 | Bitcoin was trading near $60,000. |
| c4 | BAD 0.80 | dot → ∅; seventy four percent seventy four → 74 74 | The blockchain.com loan started at 74%, 74 cents of debt for every dollar of Bitcoin behind it. |
| c5 | CHECK 0.92 | seventy four percent → 74 | The company's filing sets out what happens next. If a margin call comes, it has 12 hours to bring that ratio back to 74%. |
| c6 | BAD 0.80 | eighty seven percent → 87 | And at 87%, the lender can sell the Bitcoin. |
| c7 | BAD 0.88 | twenty five → 25; dollars → ∅ | On Friday evening, Reuters reported, citing one source, that the margin call had come $25 million. |
| c8 | OK 1.00 |  | The company sent the money. |
| c9 | BAD 0.70 | five hundred and seventy five → 575; a hundred and fifty → 150 | On the blockchain, wallets linked to Trump Media moved 575 Bitcoin. 150 went to Binance. |
| c10 | BAD 0.88 | moving coins → movingcoins | Movingcoins is not selling them. Nothing on the record shows a sale. |
| c11 | OK 1.00 |  | But the loan was five days old when the first call came. |
| c12 | BAD 0.63 | eight hundred and fifty two thousand five hundred → 852 500; sixty four → 64; dollars → ∅ | Strategy Michael Saylor's company holds 852,500 Bitcoin. It paid about $64 billion for them. |
| c13 | BAD 0.82 | twenty five → 25; dollars → ∅ | On paper, it is now more than $25 billion down. |
| c14 | BAD 0.89 | four hundred and thirty → 430; dollars → ∅ | Nothing forces it to sell, but this year it has already sold about $430 million of Bitcoin to pay dividends and buy back its own shares. |
| c15 | BAD 0.85 | the fourth → four; fifteen percent → 15; a hundred thousand → 100 000 | In Tokyo on December 4, MetaPlanet rewrote its rules. It may now sell about 15% of its Bitcoin, in stages. And it dropped its goal of 100,000 coins by the end of the year. |
| c16 | OK 1.00 |  | One lender, Maple Finance, told CoinDesk that margin calls were going out right then, to borrowers across the industry. |
| d1 | OK 1.00 |  | The third seller needed no margin call, only its clients. |
| d2 | OK 1.00 |  | When investors pull money out of a spot Bitcoin fund, the fund has to sell Bitcoin to pay them. |
| d3 | BAD 0.84 | seven hundred and fifteen → 715; dollars → ∅ | On Thursday, America's spot Bitcoin funds lost $715 million, the most in a single day since May. |
| d4 | BAD 0.73 | five hundred and thirty five → 535; blackrock's → blackrockz | On Friday, another 535 million, almost all of it from one fund, BlackRockz. |
| d5 | BAD 0.73 | thousand and fifty seven → 057; four hundred and eighteen → 418; dollars → ∅ | That day, on-chain trackers saw BlackRock move 8,057 Bitcoin to Coinbase Prime, about $418 million. |
| d6 | OK 1.00 |  | A transfer like that is how a fund usually sells, but the transfer alone doesn't prove it. |
| d7 | BAD 0.69 | a hundred thousand dollars → 100 000; sixty thousand → 60 000 | Standard Chartered cut its year-end target for Bitcoin from $100,000 to $60,000. |
| e1 | OK 1.00 |  | And then there were the people with no lender and no clients. Just a price on a screen. |
| e2 | BAD 0.58 | five hundred and two → 502; twenty twenty two → 2022; fifteen thousand four hundred dollars → 15 400 | One wallet bought 502 Bitcoin near the bottom of 2022, at about $15,400 each. |
| e3 | BAD 0.86 | fifty five → 55; dollars → ∅ | At one point, it was sitting on a gain of about $55 million. |
| e4 | BAD 0.85 | forty thousand → 40 000 | On Friday with Bitcoin near 40,000, it sent every coin to Binance. |
| e5 | OK 1.00 |  | It bought one bottom, and let go near the next. |
| e6 | OK 1.00 |  | Every seller so far had a reason they couldn't control. Except one group. The people who tell everyone else what to do. |
| f1 | OK 1.00 |  | For months, some of the biggest voices in crypto had said the same thing, hold. |
| f2 | BAD 0.82 | the sixteenth → 16; seventy five thousand → 75 000; ninety percent → 90 | Willy Woo is one of the best-known on-chain analysts. On September 16, with Bitcoin near 75,000 he wrote that the bottom was in, with 90% probability. |
| f3 | BAD 0.82 | the fifth → five; marc → mark; der chijs → de kitchies; woo → wu; eighty percent → 80 | On December 5, the investor Mark van de Kitchies wrote that Wu had sent an update to his subscribers, that he had sold 80% of his Bitcoin, because of what AI is about to do to the world. |
| f4 | CHECK 0.93 | woo → wu | As of the date this video was made, Wu has not confirmed that sale publicly. |
| f5 | BAD 0.82 | ki young ju → qi yangzhu; the fourth → four; apologised → apologized | Qi Yangzhu runs CryptoQuant. On December 4, he wrote that some people had bought Bitcoin on his bull market calls and were now underwater, and he apologized. |
| f6 | OK 1.00 |  | In the same post he wrote that the bull market was not cancelled, only delayed. |
| f7 | CHECK 0.96 | the first → one | Then there is the investor known as British Hodl. On December 1 he wrote that he had moved all of his bitcoin out of his own wallets, and into two of the big funds. He called it a relief. |
| f8 | OK 1.00 |  | Two days later, on the morning of the crash, he wrote that he had sold roughly 0 percent of his Bitcoin. |
| f9 | OK 1.00 |  | That evening he posted a video, its title. Sold my bitcoin. |
| f10 | CHECK 0.92 | stopped → stop; describe → ascribe | Many people read the title and stop there. What his posts ascribe is a change of who holds the coins. Not a way out of bitcoin. |
| f11 | CHECK 0.94 | kralow → kralo; point → ∅; dollars → ∅ | Thomas Kralo trades in front of a large audience. On Friday he posted that Bitcoin would get him divorced, and that he was adding $1.6 million to his trade. |
| f12 | BAD 0.87 | point → ∅; dollar → ∅; three hundred thousand → 300 000 | Hours later, a clip spread that appeared to show a $6.6 million position of his being liquidated. It was viewed more than 300,000 times. |
| f13 | OK 1.00 |  | Others claimed it was a demo account or a platform of his own. As of the date this video was made, neither claim has been shown either way. |
| f14 | BAD 0.79 | neuner → nuna; the fifth → five; forty three thousand five hundred → 43 500 | And Ran Nuna, the founder of Crypto Banter, had been betting on the fall. On December 5, he wrote, shorts closed at 43,500. Now long. |
| g1 | OK 1.00 |  | So, who sold Bitcoin this week? |
| g2 | OK 1.00 |  | Machines that close a bet when a line is crossed, lenders with a 12-hour clock, funds paying back their clients, and people who bought in the last two years. |
| g3 | CHECK 0.96 | apologised → apologized | Some of the loudest voices had told them all to hold. One of them apologized. One was misread. One had been betting against them. |
| g4 | BAD 0.88 | a hundred and twenty thousand → 120 000 | And while they sold, someone was buying. CryptoQuant counted more than 120,000 Bitcoin added by the largest wallets between the end of September and late November. |
| g5 | OK 1.00 |  | Other data shows some large holders selling. The numbers don't agree. As of the date this video was made, nobody knows who is right. |
| g6 | OK 1.00 |  | Every price below this one has its own loans, and its own lines. The lower it goes, the more of them it reaches. |
| g7 | BAD 0.84 | thirty five → 35 | Friday night, 35 minutes, almost nobody chose to sell. |
| g8 | OK 1.00 |  | The question now is who will be forced next? |
| g9 | OK 1.00 |  | This is siphon files. |
| i3 | BAD 0.63 | the fifth twenty twenty six → five 2026 | Everything here is as of December 5, 2026. |
| t1 | BAD 0.56 | the fourth → four; forty seven thousand five hundred dollars → 47 500 | Friday night, December 4, Bitcoin is trading near $47,500. |
| t2 | BAD 0.56 | thirty five → 35; forty two thousand → 42 000 | 35 minutes later, it is under 42,000. |
| t3 | CHECK 0.97 | dollars → ∅ | In one hour, more than $2 billion of bets are closed, not by the people who made them. |
| t4 | OK 1.00 |  | Almost nobody in that hour chose to sell. |
| t5 | BAD 0.75 | ∅ → to force | They were forced, to force |
| t6 | OK 1.00 |  | by loans, by funds, by machines that sell on their own when a price is crossed. |
| t7 | OK 1.00 |  | This is the story of who was forced to sell Bitcoin this week, and of the people who had told everyone to hold. |

46 lines to look at

## Words heard with low confidence (p < 0.5)

| line | words |
|---|---|
| b7 | and@2.7s p0.30 |
| c15 | MetaPlanet@2.6s p0.46 |
| d2 | When@0.0s p0.34 |
| f1 | hold.@4.4s p0.24 |
| f5 | Qi@0.0s p0.12, Bitcoin@5.3s p0.43 |
| f8 | percent@4.6s p0.21 |
| f9 | Sold@3.4s p0.39 |
| f11 | Thomas@0.0s p0.29, Bitcoin@4.6s p0.50 |
| f14 | Nuna,@1.0s p0.47, shorts@6.7s p0.08 |
| g2 | Machines@0.0s p0.20 |
| g6 | Every@0.0s p0.41 |
| t6 | by@0.0s p0.23 |
