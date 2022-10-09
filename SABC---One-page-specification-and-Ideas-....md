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

---

# Database Models

## Anglers
The `Angler` model extends the `django.contrib.auth.models` model for a `User`. The `User` object is for information related to site authentication, and Django specific functions. The main fields we are concerned with are:
- `username` The account username, which is unique
- `password` The user's password
- `is_superuser` Signifies if a user is a site-admin
- `first_name` The users first name
- `last_name` The users last name
- `is_active` Whether the user is active for the current year (i.e. dues collected)

The information that an `Angler` adds to the `User` is:
- `user` is a one to one mapping of the Django user object to the Angler object.
- `type` is the Angler type: guest, member, officer.
- `officer_type` indicates the officer position held, if the member is an officer.
- `image` stores the profile image for the Angler.
- `date_joined` is the date/time that the Angler joined SABC.
- `private_info` is a switch used to mask personal contact information to non-officers if True.

There will need to be functions to:
- Automatically generate users of type: officer, member and guest
- List: Officers, Members, Guests

## Tournaments
At a high level, Tournaments are events that have information related to:
- When and where it is to happen (and maybe some data that's useful for displaying).
- Anglers who fished it & their results.
- If it is a team or individual tournament (meaning, sum two weights).
- What the fee is (defaulting to our normal $20).

They are competitions where Anglers pay to compete at an agreed upon location, time and rule set to catch and weigh (or record if it is a paper tournament) the heaviest limit of fish. The pertinent data about a tournament are:
`"""This model represents a Tournament.

    Attributes:
        fee (DecimalField) Entry fee amount.
        name (CharField) Name of the tournament.
        date (DateField) Start date of the tournament.
        team (BooleanField) True if the tournament is a team tournament False otherwise.
        rampe (CharField) Word description of the ramp to use.
        lake (CharField) Lake on which the event will take place.
        rules (ForeignKey) RuleSet to be used for this event.
        start (TimeField) Tournament start time.
        finish (TimeField) Tournament end time.
        points (BooleanField) True if the tournament counts towards AoY points.
        complete (BooleanField) True if the tournament is over, False otherwise.
        ramp_url (CharField) Google maps embedable link for weigh-in location.
        limit_num (SmallIntegerField) The number of weighed fish that comprise a limit.
        multi_day (BooleanField) True if num_days > 1 False otherwise.
        max_points (SmallIntegerField) Maximim number of points for AoY (default=100)
        description (TextField) A description of the tournament details.
        facebook_url (CharField) URL to the Facebok even or page.
        instagram_url (CharField) URL to the Instagram event or page.

        objects = Manager() Manager of objects (i.e. Tournament.objects.<something>)
        results = TournamentManager() Manager of results (i.e. Tournament.results.<something>)
    """
`
There will be a need to be functions/views to:
* Add/create a tournament
* Modify a tournament
* Delete a tournament
* Enter results
* Views/Templates to display tournament information

## Teams
A team is comprised of two `Anglers` that are either member's or guests.
`
"""This model represents a team result in a tournament.

    Attributes:
        boater (ForeignKey) Pointer to the Angler that was the boater.
        result_1 (ForeignKey) Result for Angler #1.
        result_2 (ForeignKey) Result for Angler #2.
        tournament (ForeignKey) Pointer to the tournament for this TeamResult
        num_fish (SmallIntegerField) Total number of fish wieghed in.
        place_finish (SmallIntegerField) The place number the results finish overall.
        total_weight (DecimalField) The total team weight.
        num_fish_dead (SmallIntegerField) The total number of fish dead.
        num_fish_alive (SmallIntegerField) The total number of fish alive.
        penalty_weight (DecimalField) The penalty weight multiplier.
        big_bass_weight (DecimalField) The weight of the biggest bass caught by the team.
    """
`
Teams are pointers to two Anglers, one of which is designated as the boater. (we like to keep track of our "boaters")

There will need to be functions to:
* Create a team
* Delete a team
* Modify a team

## Results
Results for a tournament are comprised of the individual weights of the determined limit per `Angler` that paid to compete.
The MAXIMUM_LIMIT in Texas (where we fish 99.999% of the time) and surrounding states is 5 fish. We sometimes reduce this in the summer to 3, in order to decrease fish mortality.

So every result should point to an `Angler` and record 0 - 5 fish weights. Additionally the DEAD_FISH_PENALTY should be applied per dead fish weighed in, if applicable to the `Angler`'s result. To contend with the two different kinds of tournaments we have: weight vs. paper/length - I think the simplest way to solve this would be to allow for:
- Floating point measurements (which our scales use) for input.
- Measured Length for input.
By allowing any of the above as inputs, we can calculate the other value and then just apply the same math formulas to determine places. This should allow us to use one result type for any type of tournament.

Data the make a result are:
`
"""This model represents an individuals performance in a tournament.

    Attributes:
        angler (ForeignKey) The Angler object these results are associated with.
        buy_in (BooleanField) True if the angler bougt in, False otherwise.
        points (SmallIntegerField) The number of points awarded from the tournament.
        num_fish (SmallIntegerField) The number of fish brought to the scales (weighed).
        tournament (ForeignKey) The tournament these results are associated with.
        place_finish (SmallIntegerField) The place number the results finish overall.
        total_weight (DecimalField) The total amount of fish weighed (in pounds).
        num_fish_dead (SmallIntegerField) Number of fish weighed that were dead.
        penalty_weight (DecimalField) The total amount of weight in penalty.
        num_fish_alive (SmallIntegerField) Number of fish weighed that were alive.
        big_bass_weight (DecimalField) The weight of the biggest bass weighed.
"""
`
A PaperResult is represented by:
`
"""This model represents a Paper Tournament result.

    Attributes:
        fish1_wt (DecimalField) Length of fish1.
        fish2_wt (DecimalField) Length of fish2.
        fish3_wt (DecimalField) Length of fish3.
        fish4_wt (DecimalField) Length of fish4.
        fish5_wt (DecimalField) Length of fish4.
        fish1_len (DecimalField) Weight of fish1.
        fish2_len (DecimalField) Weight of fish2.
        fish3_len (DecimalField) Weight of fish3.
        fish4_len (DecimalField) Weight of fish4.
        fish5_len (DecimalField) Weight of fish5.
"""
`
Every result "has-a" Angler and may or may not "have-a" partner (also an `Angler`). All results contain 0-5 fish count values.

Displaying of winners, payouts and any other maths that are done on the `Results` of a `Tournaments` will be handled in the views + templates.

There will be a need to:
* Calculate total weight - dead fish penalty
* Sum two weights (if the partner is not null/blank)
* Calculate the points if buy_in=True and for buy_in=False
* Determine an overall winner in a one or multi-day tournament (i.e. sum up to 4 results, since we never fish more than 2 days)
* Calculate the length value if the decimal value is input (and vice versa)
* Calculate winnings

## Tournament Payout
Each tournament will have payout and prize information and we should track it per tournament, and persist any roll-over for big bass.
This means we'll need track this in a table, most likely per year.

Data contained in `PayOuts` are:
- `tournament` OneToOne - Foreign key to a `Tournament` instance
- `charity` decimal value of money collected for charity from entry fees
- `big_bass` decimal value of money collected for the 'Big Bass' pot
- `big_bass_paid` boolean value that indicates if the money collected for 'Big Bass' was paid out
- `club_funds` decimal value of the money collected for club funds from entry fees

There will need to be functions to:
- calculate amount paid to charity, big_bass & club funds
- determine big bass roll-over amount (if-any) for the current calendar year

## End of Year Awards
End of the year awards: Awards/Jackets/ Jerseys will be presented at year’s end to:
1. Angler of the year (based on point total).
2. Big Bass of the Year (based on heaviest fish of all year’s tournaments).
3. Top Six Anglers (based on point totals). $150 payout per `Angler` (1-6 AoY points)
4. Award for “Heavy Stringer” (Best Five Fish Stringer) for the year.

These are not really models - but queries on current/historical data. I may or may not decide to store them, as it would be easier to store some aggregated results and create views rather than calculate data on the fly. I'll make this call once I get a better idea on traffic & data size, but I expect traffic to be only slightly higher than our membership (30-ish ppl?) and the data size to be less than 100MB per year (that's mega-bytes ...)

If I do store the data, it will be like such

Data contained in `EoYAwards` are:
- `aoy` OneToOne - Foreign key to a `Angler` instance
- `aoy_points` integer value of the Angler of the Year's points
- `top_2` OneToOne - Foreign key to a `Angler` instance
- `top_2_points` integer value of points
- `top_3` OneToOne - Foreign key to a `Angler` instance
- `top_3_points` integer value of points
- `top_4` OneToOne - Foreign key to a `Angler` instance
- `top_4_points` integer value of points
- `top_5` OneToOne - Foreign key to a `Angler` instance
- `top_5_points` integer value of points
- `top_6` OneToOne - Foreign key to a `Angler` instance
- `top_6_points` integer value of points
- `big_bass_winner` OneToOne - Foreign key to a `Angler` instance
- `big_bass_weight` decimal value of the big bass of the year weight
- `calendar_year` integer value for the calendar year of the awards
- `heavy_stringer_winner` OneToOne - Foreign key to a `Angler` instance
- `heavy_stringer_wieght` decimal value of the heavy stringer weight

There will need to be functions to:
- `get_highest_points(year=current_year)`
    * MAX(results.total_points)
- `get_largest_single_fish(year=current_year)`
    * MAX(results.big_fish)
- `get_top_6_anglers_by_pts(year-current_year)`
    * select `Angler` COUNT(6) from results.points ORDERBY DESC
- `get_largest_total_weight(year=current_year)`
    * MAX(results.total_weight)

## Data Diagram
Rough drawing of the database table relationships

<img width="790" alt="data-relation" src="https://user-images.githubusercontent.com/36430727/183929706-b457ba05-5492-4b7a-8651-cb59a6bde593.png">

# Deployment

The deployment strategy for this web app will include Docker containerization. The goal will be to use a cheap cloud provider with the ability for us to deploy the the site as a container and run in production mode (DEBUG=False)

Digital Ocean (most likely choice) offers the following small nodes with 512 GB RAM - 10GB Storage and 1 CPU for $4/month
[Digital Ocean Droplet Basic Plans](https://cloud.digitalocean.com/droplets/new?i=98af0b&size=s-1vcpu-512mb-10gb&region=nyc1)

We expect traffic to be low (at least in the early stages) and Docker will give us a migration path to scale up if need be.