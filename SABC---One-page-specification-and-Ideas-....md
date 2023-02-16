# Overview
The SABC web site/web app is intending to modernize the interaction of data that was traditionally paper and spreadsheet based, into a mineable database where analytics can be used to improve club decision making.

By modernizing the interaction model with SABC members - we want to enable the ability to nominate motions, vote remotely on issues, tournament events, officers, bylaws, etc. and get accurate/timely information from a single source. We want to remotely enable - one member one vote.

# Purpose
Capture the problem space and requirements to create a web application to track SABC club data and provide a single source of information for members and potential members. The approach to this solution is focused on: Cheap (free if possible), **EASY** to use, and simplicity. I can't over state the focus on simplicity ... Everything from the models to the code need to be as _**LEAN**_ as possible!

# Background
To give a little context to the solution space that this web app intends to address, below is a description on how current club interactions take place.

## Meetings
A monthly club meeting is held on the **first** Monday of every month, unless that month conflicts with a holiday. Notice is usually given via email if there is to be a change. The meeting is chaired by the acting President, Vice-President, Secretary, or Treasurer in that order if one of the higher positions is not in attendance. If none of those officers are there ... then any officer will most likely call the meeting to order. Like many other clubs, old/new business is discussed and the tournament results from the last months event are paid to the winners. A spreadsheet printout of the current standings and the year's previous tournament results are passed around.

A couple of key things to note at this point:
1. Winners typically do NOT know how much they are to be paid in winnings.
2. Members do NOT know where they stand in the rankings for their individual & team results.

After the old/new business discussions are complete, a treasury report is usually given (if the treasurer is in attendance) and then the next month's tournament details are nominated (motioned and seconded) and voted on by those in attendance only. After that (more or less) the meeting is adjourned and usually an email is sent covering the minutes and tournament details.

More key points:
- It is possible treasurer reports can be automated (payouts) and made available to logged in members thru a web-app
- Only members in attendance decide what the entire club does, and its all based on the attendance THAT DAY
- There is no **agreed upon** method for anyone to vote on behalf of or remotely count a members vote on issues

## Tournaments
South Austin Bass Club has basically 2 kinds of tournaments: Team & Individual
- Tournaments are either 5 or 3 fish limits depending on time of year.
- Team Tournaments are similar to Individual Tournaments, except the results of *two* `Angler`s fish are summed.
- Individual or Team Tournaments (like above) can either be counted towards Angler of the Year points or not.
    * It is common for Team Tournaments to count for points.
    * Individual Tournaments that usually count for AoY points are ones that use "Paper" rule sets (see below).
- In Team Tournaments the payouts are paid to the Team that wins the tournament, NOT the highest individual weights.

### Teams
Teams can consist of 2 members, or 1 member and 1 guest. A guest may fish as a guest no more than 2 times per year, before having to join as a member in order for their weight to be counted in the next tournament they participate in.

## Rules
The rules for our tournaments are based on the club bylaws, but for data centric purposes they boil down to this:
- The angler (or team) with the highest weight of the decided upon limit: 3 or 5 fish, wins the tournament.
    * A weighable fish is defined as:
        - 14" for black bass and 12" for spotted bass (section 10E of our bylaws)
For data purposes, we will assume all fish entered, meet this prerequisite as verified by the weigh-in officials.

The only difference in this model applies to what is known as a "Paper" tournament - where fish have to be measured, and released instead of weighed in. These are almost **always** Individual Tournaments because the other person in the boat has to 'certify' the catch.

## Penalties
Dead fish cause an angler's weight to be reduced by 1/4 pound (0.25) per dead fish in ALL tournament types.
```
DEAD_FISH_PENALTY = NUM_FISH_WEIGHED - NUM_FISH_ALIVE * 0.25
```

## Tie breakers
In case of a tie, the following tiebreakers will be used:

1. The individual with the most number of fish weighed in. 
2. The individual with the largest single fish.
3. If a tie still remains, the flip of a coin will determine the winner.

There will need to functions to apply the tie break formula in the even that there are equal total weights in a result.

Tie-breaker logic:
```
Assuming RESULT_A.total_weight == RESULT_B.total_weight

IF RESULT_A.num_fish > RESULT_B.num_fish
    RESULT_A wins!
ELIF RESULT_A.num_fish < RESULT_B.num_fish
    RESULT_B wins!

IF RESULT_A.big_fish > RESULT_B.big_fish
    RESULT_A Wins!
ELIF RESULT_A.big_fish < RESULT_B.big_fish
    RESULT_B Wins!

# Coin toss equivalent
RANDOMLY_SELECT(RESULT_A, RESULT_B)
```
## How payouts are Calculated
Entry fees for our tournaments are: $20 per Angler

$20 Breakdown
- $13.00 to the Tournament Pot 1st $6.00, 2nd $4.00, 3rd $3.00
- $2.00 to the Tournament Big Bass Pot OVER 5 lbs.
- $3.00 will go towards Clubs Funds
- $2.00 Club Charity – Charity give back will be decided by a vote of club members present at the December club meeting.

Our club **ONLY** pays out the top three places, regardless of participation. So the payout can be expresses as:
```
TOTAL_RESULT_COUNT = NUM_WT_RESULTS + NUM_BUY_IN_RESULTS
1ST_PLACE = 6 * TOTAL_RESULT_COUNT
2ND_PLACE = 4 * TOTAL_RESULT_COUNT
3RD_PLACE = 3 * TOTAL_RESULT_COUNT
CLUB_FUNDS = 3 * TOTAL_RESULT_COUNT
BIG_BASS_POT = 2 * TOTAL_RESULT_COUNT + ANY_ROLL_OVER
CHARITY_FUNDS = 2 * TOTAL_RESULT_COUNT
```
**NOTE:** That is no bass over 5 lbs is weighed in, the pot for that tournament rolls over.

Key things to note:
- We won't necessarily have to add a 'paid' data field - since our club has a policy of: "Pay to weigh".
    * Entries are assumed to be collected funds.
- We can present payout analytics about tournaments to members and they can see real-time treasury data.
    * For club, charity and big-bass balances.

## How Angler of the Year (AoY) is Calculated
If the tournament is counted for AoY points, the angler with the most weight (individually - regardless of the tournament type) gets 100 points. Every place after that gets 1 less point unless the number of weighed fish = 0 (i.e. they actually fished the tournament but caught no fish), expressed below :

- 1st = 100 - (1 - 1) = 100
- 2nd = 100 - (2 - 1) = 99
- 3rd = 100 - (3 - 1) = 98
- 4th = 100 - (4 - 1) = 97
- 5th = 100 - (5 - 1) = 96
- ... and so on ...

If the angler fished the tournament and weighed no fish ... they will receive two less points that the last place that weighed in fish.
```
For all anglers that did not weigh in fish:
    IF ANGLER_RESULT.NUM_FISH_WEIGHED == 0
        lowest_weight_place = get_lowest_place_finisher(results, num_weighed_fish > 0)
    aoy_points = 100 - (lowest_weight_place - 2)
```

## Buy-ins
If a member buys-in (guests don't buy in), they will receive 2 less point than the last place of weighed fished results.
We can express this in pseudo code as:
```
for all anglers where result.buy_in is True:
    lowest_pts = get_smallest_points_from_tournament_results()
    aoy_points = 100 - (lowest_pts - 4) # for ALL anglers that buy-in
```

# Requirements
We want members, potential members and guests to be able to access all of the intended information stored in our database (at the proper level) with only a working:
1. Internet connection
2. A (somewhat) recent web browser

## User Interactions
The following shall describe the level of interaction for a web app user, based on their status in the club (or registered on the site).

In the future we hope to enable joining the club (and collecting member fees) through the website, but that is currently (as of this writing) out of scope.

### Public Information
Any user who visits the site should be able to see information about:
- Who we are (About)
- Current Calendar (For meetings and tournaments)
- Current Officer list (email info only) _??? Not sure if we're ok with this yet_
- Our current bylaws
- When the next tournament is (tournament list)

### Personal Information
To register with our site as a guest (i.e. you intend to fish an event as a "guest") you have to provide:
- Required:
    * A username
    * An email address
    * A password
- Additional:
    * First Name
    * Last Name
    * Phone Number
    - Private Info: True/False
        * If True - ONLY Officers and Site Admins can view your email address & phone number
        * Your information will be masked to members and guests, appearing as ************ instead of the real value

### Guests
With regard to logged in (authenticated users) who are **Guests**, the scope of their information visibility is:
#### What they can see
- Public information
- Profile information
- Personal Analytics
- Lake & Tournament Analytics
- Officer contact info
#### What they can't see
- Member contact information that is *private* by choice
- Voting/Nominating and other member's only polls
- Officer controls (adding Tournaments, Teams, Results, etc)

### Members
With regard to logged in (authenticated users) who are **Members**, the scope of their information visibility is:
#### What they can see
- Current year AoY standings
- Everything Guests can see
- If the members are 'Active'
- Voting/Nominating and other member's only polls
- Treasury data
#### What they can't see
- Member contact information that is *private* by choice
- Officer controls (adding Tournaments, Teams, Results, etc)

### Officers & Site Admins
 
#### What they can see
- Current year AoY standings
- Everything Guests can see
- Voting/Nominating and other member's only polls
- Treasury data
- Officer controls (adding Tournaments, Teams, Results, etc)
#### What they can't see
- The can see everything ...

### Nominating & Voting

Will require being an active member.
TBD: Future - not scoped yet (maybe look for a Django plugin)

### Password reset
Registered users will need the ability to change their password and recover their password.

### Profiles
Registered users should be able to edit their own information and an interface should be provided to allow it.

# Deployment

The deployment strategy for this web app will include Docker containerization. The goal will be to use a cheap cloud provider with the ability for us to deploy the the site as a container and run in production mode (DEBUG=False)

Digital Ocean (most likely choice) offers the following small nodes with 512 GB RAM - 10GB Storage and 1 CPU for $4/month
[Digital Ocean Droplet Basic Plans](https://cloud.digitalocean.com/droplets/new?i=98af0b&size=s-1vcpu-512mb-10gb&region=nyc1)

We expect traffic to be low (at least in the early stages) and Docker will give us a migration path to scale up if need be.