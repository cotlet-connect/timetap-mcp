# TimeTap API integration and MCP server: connect TimeTap to ChatGPT, Claude and any AI agent

**TimeTap API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your TimeTap account.** TimeTap has no official MCP server and no ChatGPT or Claude app; its API is available only on the Business and Enterprise plans (checked 28 Nov 2026). Cotlet.dev connects your own signed-in TimeTap account to any AI agent, so you ask in plain words and the AI helps you catch unconfirmed appointments, chase intake and consent forms, offer new times after no-shows, watch package credits, fill empty classes and review coupons.

## What you can ask

> List the appointments in the next 3 days with no confirmation from the client and draft a reminder for each. Send nothing yet.

> Show which reminders are switched on (email, text, timing) for each service and tell me where a client gets none.

> List clients marked no-show or cancelled in the last 14 days with their phone and email, and draft a message offering a new slot.

> List clients with an appointment this week who have not filled in the intake or consent form, and draft a nudge for each.

> Show clients with repeating appointments and for each the package credits left, and who is about to run out.

## What owners of small appointment businesses (salons, spas, massage, tutors, trainers, clinics) who run their calendar in the TimeTap Back Office ask their AI to do in TimeTap

From owners of small appointment businesses (salons, spas, massage, tutors, trainers, clinics) who run their calendar in the TimeTap Back Office' posts on Reddit, forums, review sites and the TimeTap help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Cut no-shows with reminders and a clear policy | "List the appointments in the next 3 days with no confirmation from the client and draft a reminder for each. Send nothing yet." | Daily |
| Check how many reminders go out and when | "Show which reminders are switched on (email, text, timing) for each service and tell me where a client gets none." | When you ask |
| Find clients who no-showed and offer a new time | "List clients marked no-show or cancelled in the last 14 days with their phone and email, and draft a message offering a new slot." | Weekly |
| Intake and consent forms before the first visit | "List clients with an appointment this week who have not filled in the intake or consent form, and draft a nudge for each." | Daily |
| Recurring clients and package balance | "Show clients with repeating appointments and for each the package credits left, and who is about to run out." | Weekly |
| Group classes: who is booked and what is open | "For next week's classes show spots taken and left for each class, and which ones are almost empty." | When you ask |
| Coupons and who used them | "List active coupons, how many times each was used this month, and which are expiring soon." | When you ask |
| Staff schedules and double bookings | "Show next week's appointments per staff member and flag overlaps or days with no gap for travel time." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## TimeTap API

TimeTap has an API only on the Business and Enterprise plans, with a private key under Settings, API; webhooks are mentioned for Zapier, and Zapier lists no TimeTap app (checked 28 Nov 2026). With Cotlet.dev you build your own TimeTap API: show your AI agent a job once in your signed-in TimeTap account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/timetap

Endpoints you can build in a few minutes (none of them exists until you build it):

- `unconfirmed-appointments`: Appointments in the next days with no client confirmation
- `no-shows-recent`: Clients marked no-show or cancelled in the last 14 days with their contact data
- `package-balances`: Clients with package credits left and who is about to run out
- `class-spots`: Spots taken and left for each class of a week
- `client-messages`: Send a reminder to a client after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/unconfirmed-appointments`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its TimeTap tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"timetap":{"command":"uvx","args":["timetap-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t timetap-mcp .
docker run -i --rm -e COTLET_API_KEY timetap-mcp
```

Tools: `timetap_guide`, `timetap_status`, `timetap_open`, `timetap_read`, `timetap_click`, `timetap_type`, `timetap_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install timetap-mcp        # or run it once: uvx timetap-mcp connect
timetap-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 timetap_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 timetap_agent.py status    # is TimeTap ready in your Cotlet.dev account
python3 timetap_agent.py guide     # TimeTap screens and sign-in link
python3 timetap_agent.py read      # open TimeTap, read the page, close the browser
python3 timetap_agent.py tools     # list Cotlet.dev tools
python3 timetap_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in TimeTap

These are real jobs TimeTap users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in TimeTap account.

### Reminders and no-shows

#### Can ChatGPT or Claude help cut no-shows in TimeTap with reminders and a clear policy?

Yes. TimeTap sends reminders on its own once they are switched on in Settings. With Cotlet, an automation checks every hour in the cloud for appointments in the next 3 days with no client confirmation and sends each client a reminder. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List the TimeTap appointments in the next 3 days with no confirmation from the client and draft a reminder for each. Send nothing yet."

As an API endpoint: Yes. Save the unconfirmed list as an endpoint in Cotlet and call it every morning from n8n, Make, Zapier or a script.

#### Can ChatGPT or Claude check how many reminders go out and when in TimeTap?

Yes. With Cotlet, ChatGPT or Claude reads Settings, Reminders and Notifications in your signed-in TimeTap account and lists the email and text reminders and their timing for each service, and where a client gets none. It only reads.

Ask your agent: "Show which TimeTap reminders are switched on (email, text, timing) for each service and tell me where a client gets none."

As an API endpoint: Yes. Save the reminder audit as an endpoint in Cotlet and call it monthly from n8n, Make or a script.

#### Can ChatGPT or Claude find clients who no-showed in TimeTap and offer them a new time?

Yes. With Cotlet, your agent lists clients marked no-show or cancelled in the last 14 days in TimeTap with their phone and email and drafts a message offering a new slot. Nothing is sent until you say yes.

Ask your agent: "List TimeTap clients marked no-show or cancelled in the last 14 days with phone and email, and draft a message offering a new slot."

As an API endpoint: Yes. Save the no-show list as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier.

### Forms and clients

#### Can ChatGPT or Claude check intake and consent forms before a first visit in TimeTap?

Yes. With Cotlet, your agent lists clients with an appointment this week who have not filled in the intake or consent form in TimeTap and drafts a nudge for each. Nothing is sent until you say yes.

Ask your agent: "List TimeTap clients with an appointment this week who have not filled in the intake or consent form, and draft a nudge for each."

As an API endpoint: Yes. Save the missing-forms list as an endpoint in Cotlet and call it daily from n8n, Make or Zapier.

#### Can ChatGPT or Claude show recurring clients and their package balance in TimeTap?

Yes. With Cotlet, ChatGPT or Claude reads the clients with repeating appointments in your TimeTap account and lists the package credits each has left, and who is about to run out. It only reads.

Ask your agent: "Show TimeTap clients with repeating appointments and for each the package credits left, and who is about to run out."

As an API endpoint: Yes. Save the balance list as an endpoint in Cotlet and call it every Monday from n8n, Make or a script.

### Classes, coupons and staff

#### Can ChatGPT or Claude show who is booked and what is open in my TimeTap group classes?

Yes. With Cotlet, ChatGPT or Claude reads the Class Schedule in your signed-in TimeTap account and shows spots taken and left for each class next week, and which ones are almost empty. It only reads.

Ask your agent: "For next week's TimeTap classes show spots taken and left for each class, and which ones are almost empty."

As an API endpoint: Yes. Save the class fill list as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier.

#### Can ChatGPT or Claude list my TimeTap coupons and who used them?

Yes. With Cotlet, ChatGPT or Claude reads Settings, Coupons in your TimeTap account and lists active coupons, how many times each was used this month and which ones expire soon. It only reads.

Ask your agent: "List my active TimeTap coupons, how many times each was used this month, and which are expiring soon."

As an API endpoint: Yes. Save the coupon report as an endpoint in Cotlet and call it monthly from n8n, Make or a script.

#### Can ChatGPT or Claude check my TimeTap staff schedules for double bookings?

Yes. With Cotlet, ChatGPT or Claude reads the calendar in your signed-in TimeTap Back Office, lists next week's appointments per staff member and flags overlaps or days with no gap for travel time. It only reads.

Ask your agent: "Show next week's TimeTap appointments per staff member and flag overlaps or days with no gap for travel time."

As an API endpoint: Yes. Save the schedule check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

## Questions from TimeTap users

**Does TimeTap have an API?**

TimeTap has an API only on the Business and Enterprise plans, with a private key under Settings, API; webhooks are mentioned for Zapier, and Zapier lists no TimeTap app (checked 28 Nov 2026). With Cotlet.dev you build your own TimeTap API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/timetap

**How do I connect TimeTap to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to TimeTap once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no TimeTap API key.

**Is there a way to use Claude with TimeTap?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own TimeTap account.

**Is there a TimeTap MCP server?**

TimeTap has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own TimeTap account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does TimeTap have an API or MCP server I can use for my business?**

TimeTap has no official MCP server. Its API is only on the Business and Enterprise plans, and you create the private key yourself (checked 28 Nov 2026). Cotlet.dev works in your TimeTap Back Office in a browser, on any plan, with no key.

**Can ChatGPT or Claude read my TimeTap calendar?**

Not on their own. Through Cotlet.dev they open your signed-in Back Office, read the calendar and clients, and ask you before sending or changing anything.

## Find it on

- [TimeTap on Cotlet.dev](https://cotlet.dev/integrations/mcp/timetap?utm_source=github&utm_medium=readme&utm_campaign=timetap&utm_content=find)
- [PyPI package timetap-mcp](https://pypi.org/project/timetap-mcp/)
- [Odel](https://odel.app/modules/cotlet/timetap)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/timetap/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [Tattoodo Books MCP](https://github.com/cotlet-connect/tattoodo-mcp)
- [Ovatu MCP](https://github.com/cotlet-connect/ovatu-mcp)
- [SalonUltimate MCP](https://github.com/cotlet-connect/salonultimate-mcp)
- [SalonIQ MCP](https://github.com/cotlet-connect/saloniq-mcp)
- [Noterro MCP](https://github.com/cotlet-connect/noterro-mcp)
- [SimpleSpa MCP](https://github.com/cotlet-connect/simplespa-mcp)
- [Reservio MCP](https://github.com/cotlet-connect/reservio-mcp)
- [Appointedd MCP](https://github.com/cotlet-connect/appointedd-mcp)
- [Shortcuts Software MCP](https://github.com/cotlet-connect/shortcuts-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/timetap?utm_source=github&utm_medium=readme&utm_campaign=timetap

Start free: https://cotlet.dev/signup?app=timetap&utm_source=github&utm_medium=readme&utm_campaign=timetap
