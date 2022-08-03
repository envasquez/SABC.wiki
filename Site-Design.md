The SABC web site/web app is intending to modernize the interaction of data that was traditionally paper and spreadsheet based, into a mineable database where analytics can be used to improve club decision making.

By modernizing the interaction model with SABC members - we want to enable the ability to nominate motions, vote remotely on issues, tournament events, officers, bylaws, etc. and get accurate/timely information from a single source.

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
- Individual Tournaments or either 5 or 3 fish limits depending on time of year.
- Team Tournaments are similar to Individual Tournaments, except the weights of *two* anglers fish are summed.
- Individual or Team Tournaments (like above) can either be counted towards Angler of the Year points or not.
    * It is common for Team Tournaments to count for points.
    * Individual Tournaments that usually count for AoY points are ones that use "Paper" rule sets (see below).
- In Team Tournaments the payouts are paid to the Team that wins the tournament, NOT the highest individual weights.

### Teams
Teams can consist of 2 members, or 1 member and 1 guest. A guest may fish as a guest no more than 2 times per year, before having to join as a member in order for their weight to be counted in the next tournament they participate in.

## Rules
The rules for our tournaments are based on the club bylaws, but for data centric purposes they boil down to this:
The angler (or team) with the highest weight of the decided upon limit: 3 or 5 fish, wins the tournament. The only difference in this model applies to what is known as a "Paper" tournament - where fish have to be measured, and released instead of weighed in. These are almost **always** Individual Tournaments because the other person in the boat has to 'certify' the catch.

Dead fish cause an angler's weight to be reduced by 1/4 pound (0.25) in ALL tournament types.

### Tie breakers
In case of a tie, the following tiebreakers will be used:

1. The individual with the most number of fish weighed in. 
2. The individual with the largest single fish.
3. If a tie still remains, the flip of a coin will determine the winner.

### How payouts are Calculated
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

### How Angler of the Year (AoY) is Calculated
If the tournament is counted for AoY points, the angler with the most weight (individually - regardless of the tournament type) gets 100 points. Every place after that gets 1 less point, expressed below:

`AOY_POINTS = 100 - (FINISHING_PLACE - 1)`

- 1st = 100 - (1 - 1) = 100
- 2nd = 100 - (2 - 1) = 99
- 3rd = 100 - (3 - 1) = 98
- 4th = 100 - (4 - 1) = 97
- 5th = 100 - (5 - 1) = 96
- ... and so on ...

#### Buy-ins
If a member buys-in (guests don't buy in), they will receive 1 less point than the last place of weighed fished results.
We can express this in pseudo code as:
```
if result.buy_in is True
    last_place = get_smallest_weight_result
    buy_in_pts = 100 - (last_place - 1) # for ALL buy-ins
```

# Requirements
We want members, potential members and guests to be able to access all of the intended information stored in our database (at the proper level) with only a working:
1. Internet connection
2. A (somewhat) recent web browser

## Technical
Due to its multitude of features, database abstraction, level of contribution (for modules) and most of all, class based views: The [Django](https://www.djangoproject.com) Python framework was chosen. An additional bonus feature that is useful from Django is its admin view, which can be used by club officers or site admins to edit data without restriction (or need for me to write an interface).

I'm using class based views extensibly where possible, to allow for rendering templates that are based on database information to be done with very little code. They are used for adding anglers, tournaments, results, rules, etc. and this pattern will also extend to rendering forms and tables of database information.

I chose to use `django-tables2` for class based view for rendering tables of database queries.

## User Interactions
The following shall describe the level of interaction for a web app user, based on their status in the cub (or registered on the site).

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

#### What they can see
- Current year AoY standings
- Everything Guests can see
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

---

# Database Models

## Anglers
The `Angler` model extends the `django.contrib.auth.models` model for a `User`. The `User` object is for information related to site authentication, and Django specific functions. The main fields we are concerned with are:
- username
- password
- is_staff
- First Name
- Last Name

The information that an `Angler` adds to the `User` is:
```
    user = models.OneToOneField(User, on_delete=models.PROTECT)
    type = models.CharField(max_length=10, choices=MEMBER_CHOICES, default="guest")
    officer_type = models.CharField(max_length=32, choices=CLUB_OFFICERS_TYPES, blank=True)
    image = models.ImageField(default="profile_pics/default.jpg", upload_to="profile_pics")
    date_joined = models.DateField(default=timezone.now)
    phone_number = PhoneNumberField(blank=True)
    organization = models.CharField(max_length=100, blank=True, choices=CLUBS, default="SABC")
    private_info = models.BooleanField(default=True)
```
- `user` is a one to one mapping of the Django user object to the Angler object.
- `type` is the Angler type: guest, member, officer or site-admin
- `officer_type` indicates the officer position held, if the member is an officer
- `image` stores the profile image for the Angler
- `date_joined` is the date/time that the Angler joined SABC
- `organization` is defaulted to SABC - this was added incase a single organization has more than one club.
- `private_info` is a switch used to mask personal contact information to non-officers if True

## Tournaments
Tournaments Model Description

## Teams
Teams Model Description

## Results
Results Model Description

## Rules
Rules Model Description

# Deployment

The deployment strategy for this web app will include Docker containerization. The goal will be to use a cheap cloud provider with the ability for us to deploy the the site as a container and run in production mode (DEBUG=False)

Digital Ocean (most likely choice) offers the following small nodes with 512 GB RAM - 10GB Storage and 1 CPU for $4/month
[Digital Ocean Droplet Basic Plans](https://cloud.digitalocean.com/droplets/new?i=98af0b&size=s-1vcpu-512mb-10gb&region=nyc1)

We expect traffic to be low (at least in the early stages) and Docker will give us a migration path to scale up if need be.

