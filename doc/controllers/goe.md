# GOE

<p>Please review the following descriptions of each GOE API Endpoint to gain a comprehensive understanding of the methodology employed by each endpoint.</p> <section class="content-section"> <div> <h3> <div>Run Pipe</div> </h3> </div> <p>The <a href="#/http/api-endpoints/goe/run-pipe"><strong>Run Pipe API</strong></a> is the Goals Optimization Engine’s (GOE) <strong>core</strong> API. The API helps End Investors achieve their goals by creating a personalized asset allocation plan aimed at <strong>maximizing the chances of success</strong>. If the Platform Partner accepts GOE's recommendation, it will periodically reassess progress and adjust asset allocation to maintain the highest probability of achieving their goal. GOE stands out by reallocating assets based on probability rather than maintaining a fixed asset mix over the goal time period. Throughout the process, GOE provides a probability percentage to keep the Platform Partner informed and <strong>suggests additional recommendations</strong> to improve the probability of reaching the goal. GOE considers the End Investor’s<strong> risk tolerance</strong> to manage risk and may seek to reduce risk exposure by limiting equities based on the stated risk tolerance. GOE calculates a maximum probability percentage for the goal and assigns an initial asset allocation mix based on that probability. Depending on the <strong>Goal Priority</strong> label chosen, GOE may suggest changes to the goal details to improve the probability percentage. GOE uses <strong>Dynamic Probability Programming</strong> to determine the initial asset mix and ongoing changes, working backwards in time from a set endpoint to arrive at the optimal solution. GOE calculates the <strong>optimal portfolio</strong> needed today to achieve the goal, along with the probability of achieving that goal at any possible wealth level during the goal tenure. </p> </section> <section class="content-section"> <div> <h3> <div>Unified Portfolio Advice</div> </h3> </div> <p><a href="#/http/api-endpoints/goe/unified-portfolio-advice"><strong>Unified Portfolio Advice (UPA)</strong></a> is an API built on top of the Goals Optimization Engine (GOE), enabling an End Investor to have a <strong>single portfolio for a suite of goals</strong> which are combined to form a plan. The End Investor could be someone with single or multiple goals. Available as an optional feature, the key value proposition of UPA is housing the business logic that enables it to combine <strong>several goals</strong> into a <strong>single plan</strong>, leading to a unified or a single portfolio – which allows it to utilize additional services of FT or other partners. In addition to the core outputs that GOE provides, UPA allows the End Investor to reduce their goals (UPA provides <strong>“Save More Today”</strong> and <strong>“Save More In Future”</strong> recommendations).</p> </section> <section class="content-section"> <div> <h3> <div>Initial Wealth Splitter</div> </h3> </div> <p><a href="#/http/api-endpoints/goe/initial-wealth-splitter"><strong>Initial Wealth Splitter (IWS)</strong></a> is an API that builds on top of the Goals Optimization Engine (GOE) which is made available as an optional feature. With the objective of <strong>funding goals higher up in the pecking order</strong>, IWS is used to allocate <strong>initial wealth</strong> across <strong>multiple goals</strong>. Put simply, given a lump sum initial wealth and 2 or more goals with different goal priorities, IWS will allocate the initial wealth across the different goals such that the End Investor is starting off with the amount that is most appropriate for each goal. A typical use case of IWS is at the outset of a goals-based End Investor user journey. Usually, an End Investor is limited by the amount they can invest in <strong>multiple goals</strong>; IWS helps apportion the initial wealth as per the pecking order of the goals. </p> </section> <section class="content-section"> <div> <h3> <div>GOE Simulation Engine</div> </h3> </div> <p>Available as an optional feature, the Goals Optimization Engine with <a href="#/http/api-endpoints/goe/goe-simulation-engine"><strong>Simulation of Portfolios (GOE SIMPL)</strong></a> is an API built on top of the Goals Optimization Engine (GOE). This API includes algorithmic calculations to provide recommendations for a given portfolio allocation while considering the <strong>pre & post tax rates</strong> and different <strong>account combinations</strong>, assets held and held away, for an End Investor or a household. The API also computes Social Security and Required Minimum distributions. Furthermore, the API is equipped to handle both <strong>multi-participant & custom portfolios</strong>, which are portfolios where risk and return is specified by the Platform Partner. Platform Partners input tax rates directly into the tool, which will calculate the additional sum to be added to the final goal amount. While meeting the goal, withdrawals are tax-optimized, depleting taxable accounts before retirement accounts. Expected taxes are calculated based on the Platform Partner’s specified rates for each withdrawal. GOE SIMPL builds upon Unified Portfolio Advice (UPA), a feature of the existing core GOE platform, to consolidate multiple financial goals into a single plan. The tool then offsets the plan’s goals with any Social Security benefits, running 10,000 <strong>Monte Carlo simulations</strong> to estimate the probability of achieving the set financial goals.</p> </section> <section class="content-section"> <div> <h3> <div>Goal Calculator</div> </h3> </div> <p>Available as an optional feature, the <a href="#/http/api-endpoints/goe/goal-calculator"><strong>Goal Calculator API</strong></a> is an API built on top of the Goals Optimization Engine (GOE). The API uses the core GOE algorithm to arrive at a <strong>specific goal value</strong> given a set of goal parameters. Platform Partners can use existing payload structure from the Core GOE API. The Goal Calculator API will calculate the <strong>exact goal value</strong> that aligns with the <strong>target probability</strong> and goal priority given other goal parameters. </p> </section> <section class="content-section"> <div> <h3> <div>GOE for Taxes</div> </h3> </div> <p>Available as an optional feature, <a href="#/http/api-endpoints/goe/goe-for-taxes"><strong>GOE for Taxes (GOE TO)</strong></a> is an API built on top of the Goals Optimization Engine (GOE). GOE TO leverages the capabilities of Unified Portfolio Advice (UPA), another API in the GOE ecosystem, to generate <strong>optimal portfolio advice</strong> while accounting for <strong>future tax expenses</strong>. The logic relies upon the input of tax rates, effective & capital gains provided by the Platform Partner in the UI. GOE TO methodology employs UPA to combine goals for an End Investor into a single plan. UPA combines multiple goals into a single plan. The cashflows in the plan are then netted against <strong>Social Security</strong> (if any) to incorporate that cash flow. GOE TO will then convert the remaining goal amount into a <strong>“tax-aware” goal</strong>, a goal that, post taxes, seeks to achieve the highest probability of meeting the End Investor’s requirements. The “tax-aware” goal is, by construction, higher than the original amount specified by the Platform Partner, who is asked to specify goals in post-tax dollars. Recommendations are made if a goal's probability falls below the desired level, including <strong>“Save more today”</strong> and <strong>“Goal reduction”</strong>, sometimes eliminating lower priority goals altogether. </p> </section> <section class="content-section"> <div> <h3> <div>GOE with Annuities (Under Development)</div> </h3> </div> <p><a href="#/http/api-endpoints/goe/goe-with-annuities-under-development"><strong>GOE with Annuities</strong></a> is an API built on top of the Goals Optimization Engine (GOE). This API is for End Investors who are preparing for retirement, providing investment advice, <strong>guaranteed income allocation</strong> advice and spenddown advice post – retirement. This solution takes into account the End Investor’s investment horizon, investable assets, current guaranteed income, and other assets to create a financial plan that adapts over time. By recommending <strong>guaranteed income purchases</strong>, End Investors are provided a safety net - a guaranteed income source that <strong>covers fixed expenses</strong> throughout retirement. While guaranteed income offers stability, End Investors also maintain sufficient exposure to the capital markets. This allows for the potential to capture market upside while safe guarding against downturns. For End Investors interested in deferred income, the solution recommends staggered <strong>deferred annuity purchases</strong> during the pre-retirement accumulation phase. These deferred annuities accumulate income over time aligning with the End Investor’s goals. For End Investors in their post-retirement phase, the solution recommends <strong>immediate annuities</strong>. </p> </section> <section class="content-section"> <div ><h3><div>Advice Status (Under Development)</div></h3></div> <p>The <a href="#/http/api-endpoints/goe/advice-status-under-development"><strong>Advice Status API</strong></a> is leveraged by GOE to track the utilization of an End Investor’s goal lifecycle investment advice by Platform Partners. Each time a Platform Partner calls a GOE API, they receive a <strong>unique Advice ID</strong> in the respective response. On a regular basis, Platform Partners <strong>submit a list</strong> of these provided Advice IDs in a call to the <strong>Advice Status API</strong>. This submission includes the respective Advice IDs and the corresponding timestamps that correlate to the execution status: Completely Traded, Partially Traded, Final Proposal, Draft, and Test. GOE leverages this information to monitor the End Investor’s goal investment lifecycle.</p></section><section class="content-section"><div ><h3><div >Advice Lookup (Under Development)</div></h3></div><p>The <a href="#/http/api-endpoints/goe/advice-lookup-under-development"><strong>Advice Lookup</strong></a> endpoint allows Platform Partners to retrieve detailed information for a <strong>historical API request</strong> by providing an <strong>Advice ID</strong>. This endpoint returns the original request payload, APIresponse, and associated metadata such as ID, API endpoint invoked, and timestamp. It is intended to supportauditing, troubleshooting, and tracking usage of advice implemenation.</p></section><section class="content-section"><div><h3><div>Enhanced Wealth Splitter (Under Development)</div></h3></div><p><a href="#/http/api-endpoints/goe/goe-enhanced-initial-wealth-splitter-under-development"><strong>Enhanced Wealth Splitter (EWS)</strong></a> is an API built on top of the Goals Optimization Engine (GOE), and an evolution of the Initial Wealth Splitter API. Designed for End Investors managing multiple financial goals simultaneously, EWS intelligently distributes account balances and future contributions across goals with a single governing objective: <strong>fund higher-priority goals first</strong>. Goals are ranked by priority, tenure, and withdrawal schedule, and funded sequentially using a <strong>waterfall model</strong> — ensuring needs are secured before wants, and wants before wishes. EWS also respects <strong>goal-level funding constraints</strong> configured at the tenant level, ensuring that each goal draws from only eligible account types in the prescribed order. For instance, education goals draw from education accounts before brokerage, while retirement goals draw from brokerage before retirement accounts. EWS operates both at onboarding and at <strong>every subsequent reallocation</strong>, continuously adapting as the End Investor's financial picture evolves — <strong>redirecting freed-up resources</strong> from completed goals toward remaining ones. This dynamic, rules-driven engine gives Platform Partners a principled and transparent framework for managing complex, multi-goal portfolios across the full financial lifecycle.</p></section>


```php
$goeApi = $client->getGoeApi();
```

## Class Name

`GoeApi`

## Methods

* [Run Pipe](../../doc/controllers/goe.md#run-pipe)
* [Unified Portfolio Advice](../../doc/controllers/goe.md#unified-portfolio-advice)
* [Initial Wealth Splitter](../../doc/controllers/goe.md#initial-wealth-splitter)
* [GOE Simulation Engine](../../doc/controllers/goe.md#goe-simulation-engine)
* [Goal Calculator](../../doc/controllers/goe.md#goal-calculator)
* [GOE for Taxes](../../doc/controllers/goe.md#goe-for-taxes)
* [GOE with Annuities Under Development](../../doc/controllers/goe.md#goe-with-annuities-under-development)
* [GOE Enhanced Initial Wealth Splitter Under Development](../../doc/controllers/goe.md#goe-enhanced-initial-wealth-splitter-under-development)
* [Advice Status Under Development](../../doc/controllers/goe.md#advice-status-under-development)
* [Advice Lookup Under Development](../../doc/controllers/goe.md#advice-lookup-under-development)


# Run Pipe

The <b>Run Pipe API</b> is the core of the Goals Optimization Engine (GOE), dynamically generating and adjusting personalized asset allocations using backward-looking <b>dynamic programming</b> to maximize goal success probability while factoring in risk tolerance, goal priority, and real-time progress.

```php
function runPipe(RunPipeInputModel $body, ?string $version = '4'): ApiResponse
```

## Authentication

This endpoint requires [JWTBearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RunPipeInputModel`](../../doc/models/run-pipe-input-model.md) | Body, Required | - |
| `version` | `?string` | Header, Optional | **Default**: `'4'` |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`RunPipeResponseModelV4`](../../doc/models/run-pipe-response-model-v4.md).

## Example Usage

```php
$body = RunPipeInputModelBuilder::init(
    true,
    true,
    true,
    true,
    true,
    ReallocationFreq::YEARLY,
    1000000,
    250000,
    '13-01-2025',
    '10-10-2059',
    GoalPriority1::NEED,
    [
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ],
    RiskProfile5::AGGRESSIVE,
    ScenarioType4::REGULAR,
    InfusionType1::YEARLY
)
    ->reallocate(true)
    ->cashflowDate('11-10-2025')
    ->currentWealth(250000)
    ->currDate('13-01-2025')
    ->currentPortfolioId(null)
    ->currentAge(39)
    ->build();

$version = '4';

$goeApi = $client->getGoeApi();
$apiResponse = $goeApi->runPipe(
    $body,
    $version
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'RunPipeResponseModelV4:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`MessageException`](../../doc/models/message-exception.md) |
| 404 | Not Found | [`ValidationMessageOneException`](../../doc/models/validation-message-one-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessageException`](../../doc/models/internal-server-message-exception.md) |


# Unified Portfolio Advice

<b>Unified Portfolio Advice (UPA)</b> is an API layer built on top of the Goals Optimization Engine (GOE) that consolidates <b>multiple financial goals</b> into a <b>single portfolio plan</b>, enabling integration with Platform Partner services, while also offering goal reduction recommendations to enhance plan success.

```php
function unifiedPortfolioAdvice(
    UnifiedPortfolioAdviceInputModelV4 $body,
    ?string $detailedResponse = null
): ApiResponse
```

## Authentication

This endpoint requires [JWTBearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UnifiedPortfolioAdviceInputModelV4`](../../doc/models/unified-portfolio-advice-input-model-v4.md) | Body, Required | - |
| `detailedResponse` | `?string` | Header, Optional | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpAv4ResponseModel`](../../doc/models/up-av-4-response-model.md).

## Example Usage

```php
$body = UnifiedPortfolioAdviceInputModelV4Builder::init(
    true,
    true,
    true,
    true,
    true,
    ReallocationFreq2::YEARLY,
    86000,
    [
        0,
        4000,
        4000,
        4000,
        4000,
        4000,
        4000,
        4000,
        4000,
        4000,
        -21000,
        -19000,
        -75000,
        -23000,
        -23000,
        -23000
    ],
    RiskProfile6::AGGRESSIVE,
    Infusiontype5::YEARLY,
    [
        GoalProfileBuilder::init(
            'Goal1',
            [
                25000
            ],
            '01-01-2021',
            '01-01-2031',
            Priority::NEED,
            Scenariotype2::REGULAR
        )->build(),
        GoalProfileBuilder::init(
            'Goal2',
            [
                52000
            ],
            '01-01-2021',
            '01-01-2033',
            Priority::NEED,
            Scenariotype2::REGULAR
        )->build(),
        GoalProfileBuilder::init(
            'Goal3',
            [
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000
            ],
            '01-01-2022',
            '01-01-2036',
            Priority::NEED,
            Scenariotype2::RETIREMENT
        )->build(),
        GoalProfileBuilder::init(
            'Goal4',
            [
                21000,
                21000,
                21000,
                21000,
                21000
            ],
            '01-01-2032',
            '01-01-2036',
            Priority::NEED,
            Scenariotype2::RETIREMENT
        )->build()
    ]
)
    ->cashflowDate('01-01-2021')
    ->currentWealth(null)
    ->currentPortfolioId(null)
    ->currDate('04-01-2021')
    ->calibrateGoalRec(true)
    ->build();

$goeApi = $client->getGoeApi();
$apiResponse = $goeApi->unifiedPortfolioAdvice($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpAv4ResponseModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationMessageOneException`](../../doc/models/validation-message-one-exception.md) |
| 404 | Not Found | [`MessageException`](../../doc/models/message-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessageException`](../../doc/models/internal-server-message-exception.md) |


# Initial Wealth Splitter

<b>Initial Wealth Splitter (IWS)</b> is an optional API built on top of GOE that allocates an <b>End Investor’s lump-sum</b> initial wealth across <b>multiple goals</b> based on their priority, ensuring higher-priority goals are funded first and transparently displaying the prioritization logic to Platform Partners.

```php
function initialWealthSplitter(WealthSplitterInputModel $body): ApiResponse
```

## Authentication

This endpoint requires [JWTBearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`WealthSplitterInputModel`](../../doc/models/wealth-splitter-input-model.md) | Body, Required | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`WealthSplitterOutputModel`](../../doc/models/wealth-splitter-output-model.md).

## Example Usage

```php
$body = WealthSplitterInputModelBuilder::init(
    '1-01-2020',
    RiskProfile8::CONSERVATIVE,
    [
        GoalProfileListWealthSplitterModelBuilder::init(
            'Goal_1',
            1000000,
            'Saving',
            141412,
            WeathSplitterGoalPriorityAttribute::NEED,
            'monthly',
            [
                0,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                400,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                -15000,
                0
            ],
            '10-10-2080',
            ScenarioType3::RETIREMENT
        )
            ->cashflowDate('15-06-2020')
            ->additionalProperty('goal_priority_prob', ApiHelper::deserialize('0.85'))
            ->build(),
        GoalProfileListWealthSplitterModelBuilder::init(
            'Goal_2',
            1000000,
            'Fixed',
            897494,
            WeathSplitterGoalPriorityAttribute::DREAM,
            'yearly',
            [
                0,
                4000,
                -30000,
                0
            ],
            '10-10-2023',
            ScenarioType3::RETIREMENT
        )
            ->cashflowDate('11-10-2020')
            ->additionalProperty('goal_priority_prob', ApiHelper::deserialize('0.5'))
            ->build()
    ]
)
    ->currDate('13-01-2021')
    ->build();

$goeApi = $client->getGoeApi();
$apiResponse = $goeApi->initialWealthSplitter($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'WealthSplitterOutputModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationMessageOneException`](../../doc/models/validation-message-one-exception.md) |
| 404 | Not Found | [`MessageException`](../../doc/models/message-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessageException`](../../doc/models/internal-server-message-exception.md) |


# GOE Simulation Engine

<b>GOE SIMPL</b> is an advanced API built on the Goals Optimization Engine that simulates portfolio outcomes using <b>tax-aware logic</b>, Social Security offsets, and <b>Monte Carlo</b> simulations to optimize multi-goal financial plans for individuals or households, including support for custom portfolios and pre/post-tax account structures.

```php
function goeSimulationEngine(GoeSimulationEngineInputModel $body): ApiResponse
```

## Authentication

This endpoint requires [JWTBearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GoeSimulationEngineInputModel`](../../doc/models/goe-simulation-engine-input-model.md) | Body, Required | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GoeSimulationEngineOutputModel`](../../doc/models/goe-simulation-engine-output-model.md).

## Example Usage

```php
$body = GoeSimulationEngineInputModelBuilder::init(
    false,
    RiskProfile3::AGGRESSIVE,
    false,
    InfusionType2::YEARLY,
    TaxRates2Builder::init(
        0.15,
        0.1,
        0.15,
        0.2
    )->build(),
    Household2Builder::init(
        '1',
        [
            MemberBuilder::init(
                MemberType1::PRIMARY,
                '6c60b501-8957-4393-9323-1dbf6195a00f',
                '01-1980',
                45,
                65,
                1,
                65
            )
                ->existingMonthlySocialSecurityAmount(51)
                ->additionalProperty('lifeExpectancy', ApiHelper::deserialize('93'))
                ->build()
        ]
    )
        ->stateOfResidence('TX')
        ->build(),
    [
        AccountBuilder::init(
            '81571',
            'T',
            [
                '6c60b501-8957-4393-9323-1dbf6195a00f'
            ],
            20000,
            [
                CategoryBuilder::init(
                    'CASH',
                    '10',
                    1,
                    20000,
                    20000
                )->build()
            ],
            CashflowDetails2Builder::init(
                '02-05-2025',
                '02-05-2045'
            )
                ->cashflowAmt(
                    [
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0
                    ]
                )
                ->build()
        )->build()
    ],
    [
        GoalProfileSimulationEngineBuilder::init(
            '39643636326436662d633738642d346230652d386136302d353162363338656162396366',
            '02-05-2045',
            '02-05-2073',
            Priority2::NEED,
            'non-education',
            [
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000
            ],
            'retirement'
        )->build()
    ]
)
    ->isNewGoalPriority(false)
    ->currentPortfolioId(null)
    ->currDate('02-05-2025')
    ->computeSocialSecurity(false)
    ->useSocialSecurityForGoals(true)
    ->cashflowDate('02-05-2025')
    ->isNewInvestmentTenure(false)
    ->isNewGoal(false)
    ->colaRate(0)
    ->targetPortfolio(
        TargetPortfolio2Builder::init()
            ->meanReturn(0.032)
            ->standardDeviation(0.006)
            ->build()
    )
    ->build();

$goeApi = $client->getGoeApi();
$apiResponse = $goeApi->goeSimulationEngine($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GoeSimulationEngineOutputModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found | [`MessageException`](../../doc/models/message-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessageGeneralException`](../../doc/models/internal-server-message-general-exception.md) |


# Goal Calculator

The <b>Goal Calculator API</b> is a GOE-based tool that computes a <b>precise goal value</b> aligned with a <b>target probability</b> and goal priority using the core GOE algorithm and existing payload structures.

```php
function goalCalculator(GoalCalculatorInputModel $body): ApiResponse
```

## Authentication

This endpoint requires [JWTBearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GoalCalculatorInputModel`](../../doc/models/goal-calculator-input-model.md) | Body, Required | - |

## Response Type

**200**: Successful Response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GoalCalculatorOutputModel`](../../doc/models/goal-calculator-output-model.md).

## Example Usage

```php
$body = GoalCalculatorInputModelBuilder::init(
    true,
    true,
    true,
    true,
    ReallocationFreq::YEARLY,
    false,
    ScenarioType1::RETIREMENT,
    RiskProfile1::CONSERVATIVE,
    941897,
    GoalCalculatorGoalPriorityAttribute::NEED,
    0,
    '01-01-2020',
    '10-10-2023',
    InfusionType1::YEARLY,
    [
        0,
        4000,
        4000,
        -1,
        0
    ]
)
    ->reallocate(true)
    ->currentPortfolioId(null)
    ->currDate('13-01-2021')
    ->currentWealth(941897)
    ->cashflowDate('25-01-2020')
    ->currentAge(15)
    ->retirementAge(60)
    ->build();

$goeApi = $client->getGoeApi();
$apiResponse = $goeApi->goalCalculator($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GoalCalculatorOutputModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationMessageOneException`](../../doc/models/validation-message-one-exception.md) |
| 404 | Not Found | [`MessageException`](../../doc/models/message-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessageException`](../../doc/models/internal-server-message-exception.md) |


# GOE for Taxes

<b>GOE for Taxes (GOE TO)</b> is a <b>tax-aware</b> API built on the Goals Optimization Engine and Unified Portfolio Advice that <b>optimizes asset allocation</b> and generates trade recommendations, adjusting goals and cashflows to maximize post-tax goal success probability through dynamic planning and Social Security offsets.

```php
function goeForTaxes(GoeForTaxesInputModel $body): ApiResponse
```

## Authentication

This endpoint requires [JWTBearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GoeForTaxesInputModel`](../../doc/models/goe-for-taxes-input-model.md) | Body, Required | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GoeForTaxesOutputModel`](../../doc/models/goe-for-taxes-output-model.md).

## Example Usage

```php
$body = GoeForTaxesInputModelBuilder::init(
    false,
    false,
    false,
    false,
    false,
    true,
    RiskProfile2::AGGRESSIVE,
    InfusionType2::YEARLY,
    TaxRatesDic2Builder::init(
        0.15,
        0.1,
        0.15,
        0.2
    )->build(),
    HouseholdGoeForTaxesObj2Builder::init(
        '1',
        [
            MemberGoeForTaxesObjBuilder::init(
                MemberType::PRIMARY,
                'eff63fdb-1ed8-41be-a0f8-7788fdac728c',
                '02-1959',
                66,
                93,
                400,
                65
            )
                ->existingMonthlySocialSecurityAmount(10)
                ->additionalProperty('lifeExpectancy', ApiHelper::deserialize('93'))
                ->build()
        ]
    )
        ->stateOfResidence('KS')
        ->build(),
    [
        GoeToAccountAttrBuilder::init(
            'dbcd5e3d-55fb-45f6-a654-d720f056a071',
            'D',
            [
                'eff63fdb-1ed8-41be-a0f8-7788fdac728c'
            ],
            2,
            [
                GoeToCategoryBuilder::init(
                    'CASH',
                    '10',
                    1,
                    2,
                    2
                )->build()
            ],
            GoeToCashflowDetails2Builder::init(
                '02-05-2025',
                '02-05-2051'
            )
                ->cashflowAmt(
                    [
                        2500,
                        2575,
                        2652,
                        2732,
                        2814,
                        2898,
                        2985,
                        3075,
                        3167,
                        3262,
                        3360,
                        3461,
                        3564,
                        3671,
                        3781,
                        3895,
                        4012,
                        4132,
                        4256,
                        4384,
                        4515,
                        4651,
                        4790,
                        4934,
                        5082,
                        5234,
                        5391
                    ]
                )
                ->build()
        )
            ->accountType('IRA')
            ->build()
    ],
    [
        GoalProfileGoeForTaxesAttrBuilder::init(
            '39623865346539642d366234362d343639362d393332332d356134356563653030336130',
            '02-05-2052',
            '02-05-2052',
            Priority1::NEED,
            'non-education',
            [
                666
            ],
            'retirement'
        )->build()
    ]
)
    ->isNearTermVolatility(false)
    ->currentPortfolioId(null)
    ->currDate('02-05-2025')
    ->computeSocialSecurity(false)
    ->useSocialSecurityForGoals(true)
    ->cashflowDate('02-05-2025')
    ->colaRate(0.03)
    ->build();

$goeApi = $client->getGoeApi();
$apiResponse = $goeApi->goeForTaxes($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GoeForTaxesOutputModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found | [`MessageException`](../../doc/models/message-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessageGeneralException`](../../doc/models/internal-server-message-general-exception.md) |


# GOE with Annuities Under Development

<b>GOE with Annuities</b> is a retirement-focused API built on the Goals Optimization Engine that provides adaptive financial planning by recommending deferred and immediate <b>annuity purchases</b> to ensure guaranteed income for fixed expenses, while maintaining market exposure to support long-term growth.

```php
function goeWithAnnuitiesUnderDevelopment(GoeWithAnnuitiesInputModel $body): ApiResponse
```

## Authentication

This endpoint requires [JWTBearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GoeWithAnnuitiesInputModel`](../../doc/models/goe-with-annuities-input-model.md) | Body, Required | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AnnuitiesResponseModel`](../../doc/models/annuities-response-model.md).

## Example Usage

```php
$body = GoeWithAnnuitiesInputModelBuilder::init(
    true,
    '01-01-1981',
    61,
    66,
    82,
    350000,
    1260000,
    8750,
    ContributionFreq::MONTHLY,
    210000,
    '01-01-2024',
    RiskProfile4::AGGRESSIVE,
    100,
    false,
    false
)
    ->annuityPrice(
        [
            AnnuityPriceBuilder::init(
                43,
                [
                    ValueBuilder::init(
                        2024,
                        120
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                44,
                [
                    ValueBuilder::init(
                        2025,
                        115
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                45,
                [
                    ValueBuilder::init(
                        2026,
                        110
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                46,
                [
                    ValueBuilder::init(
                        2027,
                        105
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                47,
                [
                    ValueBuilder::init(
                        2028,
                        100
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                48,
                [
                    ValueBuilder::init(
                        2029,
                        95
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                49,
                [
                    ValueBuilder::init(
                        2030,
                        90
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                50,
                [
                    ValueBuilder::init(
                        2031,
                        85
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                51,
                [
                    ValueBuilder::init(
                        2032,
                        80
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                52,
                [
                    ValueBuilder::init(
                        2033,
                        75
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                53,
                [
                    ValueBuilder::init(
                        2034,
                        70
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                54,
                [
                    ValueBuilder::init(
                        2035,
                        65
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                55,
                [
                    ValueBuilder::init(
                        2036,
                        64
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                56,
                [
                    ValueBuilder::init(
                        2037,
                        63
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                57,
                [
                    ValueBuilder::init(
                        2038,
                        62
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                58,
                [
                    ValueBuilder::init(
                        2039,
                        61
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                59,
                [
                    ValueBuilder::init(
                        2040,
                        60
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                60,
                [
                    ValueBuilder::init(
                        2041,
                        59
                    )->build()
                ]
            )->build(),
            AnnuityPriceBuilder::init(
                61,
                [
                    ValueBuilder::init(
                        2042,
                        58
                    )->build()
                ]
            )->build()
        ]
    )
    ->currentAnnuityBalance(35000)
    ->retirementIncomeGoal(25000)
    ->drawdownAgeSs(64)
    ->incomeFromSs(10000)
    ->otherIncome(25000)
    ->currentPortfolioId(null)
    ->calculateRetirementIncomeGoal(false)
    ->additionalProperty('balanceProportion', ApiHelper::deserialize('0.1'))
    ->additionalProperty('currAge', ApiHelper::deserialize('43'))
    ->additionalProperty('jobTenure', ApiHelper::deserialize('31'))
    ->additionalProperty('maritalStatus', ApiHelper::deserialize('"married"'))
    ->additionalProperty('spousalSalary', ApiHelper::deserialize('250000'))
    ->build();

$goeApi = $client->getGoeApi();
$apiResponse = $goeApi->goeWithAnnuitiesUnderDevelopment($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AnnuitiesResponseModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationMessageOneException`](../../doc/models/validation-message-one-exception.md) |
| 404 | Not Found | [`MessageException`](../../doc/models/message-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessageException`](../../doc/models/internal-server-message-exception.md) |


# GOE Enhanced Initial Wealth Splitter Under Development

<b>Enhanced Wealth Splitter (EWS)</b> is an evolution of the Initial Wealth Splitter API, both built on top of the core GOE Engine. Given a pool of accounts and future contributions, EWS <b>optimally apportions available balances</b> across <b>multiple End Investor goals</b> — while ensuring, higher-ranked goals are fully funded before resources flow to lower-priority ones.

```php
function goeEnhancedInitialWealthSplitterUnderDevelopment(EwsInputModel $body): ApiResponse
```

## Authentication

This endpoint requires [JWTBearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`EwsInputModel`](../../doc/models/ews-input-model.md) | Body, Required | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`EwsResponseModel`](../../doc/models/ews-response-model.md).

## Example Usage

```php
$body = EwsInputModelBuilder::init(
    EwsGoalProfileBuilder::init(
        [
            EwsGoalProfileItemBuilder::init(
                600000,
                '01-01-2028',
                '01-12-2030',
                'G_1',
                Goalpriority::NEED,
                Scenariotype::RETIREMENT,
                Goalfrequency::YEARLY
            )
                ->bequestAmount(0)
                ->goalName('Retirement Living Expenses')
                ->goalRank(1)
                ->currentPortfolioId(null)
                ->portfolioSetLabel('default')
                ->accountMapping(
                    [
                        EwsAccountMappingItemBuilder::init(
                            1,
                            'A_1'
                        )->build()
                    ]
                )->build(),
            EwsGoalProfileItemBuilder::init(
                550000,
                '01-12-2030',
                '01-12-2030',
                'G_2',
                Goalpriority::WANT,
                Scenariotype::REGULAR,
                Goalfrequency::YEARLY
            )
                ->bequestAmount(0)
                ->goalName('Child\'s College Fund')
                ->goalRank(2)
                ->currentPortfolioId(null)
                ->portfolioSetLabel('default')
                ->accountMapping(
                    [
                        EwsAccountMappingItemBuilder::init(
                            1,
                            'A_1'
                        )->build()
                    ]
                )->build()
        ]
    )->build(),
    EwsInvestmentDetails2Builder::init(
        45,
        [
            EwsInvestmentItemBuilder::init(
                'A_1',
                160000,
                [
                    EwsAccountInfusionItemBuilder::init(
                        '08-01-2026',
                        0
                    )->build(),
                    EwsAccountInfusionItemBuilder::init(
                        '01-01-2027',
                        180000
                    )->build(),
                    EwsAccountInfusionItemBuilder::init(
                        '01-01-2028',
                        180000
                    )->build(),
                    EwsAccountInfusionItemBuilder::init(
                        '01-01-2029',
                        180000
                    )->build(),
                    EwsAccountInfusionItemBuilder::init(
                        '01-01-2030',
                        180000
                    )->build()
                ],
                '01-01-2030',
                Infusiontype::YEARLY
            )
                ->fundingType('incomeSources')
                ->build()
        ]
    )
        ->currDate('08-01-2026')
        ->build(),
    Riskprofile::AGGRESSIVE
)->build();

$goeApi = $client->getGoeApi();
$apiResponse = $goeApi->goeEnhancedInitialWealthSplitterUnderDevelopment($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'EwsResponseModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationMessageOneException`](../../doc/models/validation-message-one-exception.md) |
| 404 | Not Found | [`MessageException`](../../doc/models/message-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessageException`](../../doc/models/internal-server-message-exception.md) |


# Advice Status Under Development

The <b>Advice Status API</b> is utilized by Platform Partners to provide GOE with a list of unique Advice IDs with their corresponding execution status. GOE leverages this information to monitor the End Investor’s goal investment lifecycle.

```php
function adviceStatusUnderDevelopment(AdvicePayload $body): ApiResponse
```

## Authentication

This endpoint requires [JWTBearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AdvicePayload`](../../doc/models/advice-payload.md) | Body, Required | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BulkUpsertAdvice`](../../doc/models/bulk-upsert-advice.md).

## Example Usage

```php
$body = AdvicePayloadBuilder::init()
    ->completelyTraded(
        [
            CompletelyTradedEntryBuilder::init(
                [
                    '68cb7e2eb6434ec5aeb0e7d721e48e9e'
                ],
                '20250722T145113Z'
            )->build(),
            CompletelyTradedEntryBuilder::init(
                [
                    'd9b057db6c3c4814968edfa1708f3924',
                    '5ede8559226b4b688c654aac75a59a12',
                    'ca646c91dcee4ff58ce2a989f0240451'
                ],
                '20250722T145113Z'
            )->build()
        ]
    )
    ->draft(
        [
            DraftEntryBuilder::init(
                '0b0d0b9afa5940a188ff6c1f65b887f9'
            )->build()
        ]
    )
    ->test(
        [
            TestEntryBuilder::init(
                [
                    '4c5c903f955d402f9cb0aa5029c60267',
                    'test999-888888'
                ],
                '20251130T145113Z'
            )->build()
        ]
    )->build();

$goeApi = $client->getGoeApi();
$apiResponse = $goeApi->adviceStatusUnderDevelopment($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BulkUpsertAdvice:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "status": "success",
  "updated": [
    "68cb7e2eb6434ec5aeb0e7d721e48e9e",
    "d9b057db6c3c4814968edfa1708f3924",
    "5ede8559226b4b688c654aac75a59a12",
    "ca646c91dcee4ff58ce2a989f0240451",
    "d43eaa626d53431695275bbe52a9e7c7",
    "38818da94653452aaa0f16d730b9de62",
    "89a8a5ade9bf433180e21b8b8369df56",
    "0b0d0b9afa5940a188ff6c1f65b887f9"
  ],
  "failed": [],
  "invalid_ids": [],
  "total_processed": 8,
  "chunks_processed": 1,
  "message": "success",
  "adviceID": "902cd72bbe644001a5606cb0d83a3982"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationMessageOneException`](../../doc/models/validation-message-one-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessageGeneralException`](../../doc/models/internal-server-message-general-exception.md) |


# Advice Lookup Under Development

The <b>Advice Lookup</b> endpoint returns request, response, and related metadata for a historical API request when provided with an Advice ID. Due to API security constraints, clients can only retrieve data for Advice IDs that they originally generated. As a result, the sample payload is only valid when used with the default GOE Developer Hub ID.

```php
function adviceLookupUnderDevelopment(AdviceLookupRequest $body): ApiResponse
```

## Authentication

This endpoint requires [JWTBearer](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AdviceLookupRequest`](../../doc/models/advice-lookup-request.md) | Body, Required | - |

## Response Type

**200**: Successful response with historical audit data

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AdviceLookupResponse`](../../doc/models/advice-lookup-response.md).

## Example Usage

```php
$body = AdviceLookupRequestBuilder::init(
    'e0623d22d2d843ee94634438e64375b4'
)->build();

$goeApi = $client->getGoeApi();
$apiResponse = $goeApi->adviceLookupUnderDevelopment($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AdviceLookupResponse:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "statusCode": 200,
  "message": "Success",
  "body": {
    "adviceId": "e0623d22d2d843ee94634438e64375b4",
    "createdAt": "2025-12-16T19:37:07.368138",
    "userEmail": "goe-api-portal@franklintempleton.com",
    "apiName": "/v3/runPipe",
    "payload": {
      "isNewRiskProfile": true,
      "isNewInvestmentTenure": true,
      "isNewGoalPriority": true,
      "isNewGoal": true,
      "cashflowDate": "01-01-2028",
      "getPath": true,
      "reallocationFreq": "yearly",
      "goalAmount": 13000,
      "initialInvestment": 11000,
      "currentWealth": 11000,
      "startDate": "01-10-2024",
      "endDate": "01-01-2028",
      "goalPriority": "Need",
      "infusions": [
        0,
        100,
        100,
        100,
        0
      ],
      "riskProfile": "aggressive",
      "scenarioType": "regular",
      "infusionType": "yearly",
      "currDate": "01-10-2024",
      "reallocate": false,
      "requiredDataAvailable": true
    },
    "response": {
      "statusCode": 200,
      "message": "Success",
      "body": {
        "analysisReport": {
          "currentGoalProbability": 0.5842,
          "pDeltaCurrentGoalProbability": 0.5386,
          "recommendedPortfolioId": 16,
          "meetGoalPriority": false,
          "isGoalRealistic": true,
          "oneTimeTopUp": 1458,
          "yearlyTopUpAccumulation": 490,
          "monthlyTopUpAccumulation": 0,
          "yearlyTopUpDecumulation": 0,
          "monthlyTopUpDecumulation": 0,
          "recommendedTenure": "Goal probability at T+2 years : 76% ; Goal probability at T+4 years : 86%",
          "bankruptcyMsg": "NA"
        },
        "pathReport": {
          "portfolioPath": [
            16,
            16,
            16,
            16
          ],
          "wealthPath": {
            "default": [
              11000,
              11238,
              11338,
              11438,
              11438
            ],
            "pessimistic": [
              11000,
              11238,
              11338,
              11438,
              11438
            ],
            "optimistic": [
              11000,
              12405,
              14036,
              14932,
              15589
            ],
            "defaultPercentile": "85%",
            "pessimisticPercentile": "90%",
            "optimisticPercentile": "10%"
          }
        }
      },
      "adviceID": "e0623d22d2d843ee94634438e64375b4"
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationMessageOneException`](../../doc/models/validation-message-one-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessageGeneralException`](../../doc/models/internal-server-message-general-exception.md) |

