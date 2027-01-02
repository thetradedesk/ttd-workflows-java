# AdGroup

## Overview

### Available Operations

* [createAdGroup](#createadgroup) - Create a new ad group
* [updateAdGroup](#updateadgroup) - Update an ad group
* [archiveAdGroups](#archiveadgroups) - Archive multiple ad groups
* [createAdGroupsJob](#createadgroupsjob) - Submit a job to create multiple new ad groups
* [updateAdGroupsJob](#updateadgroupsjob) - Submit a job to update multiple ad groups

## createAdGroup

Create a new ad group

### Example Usage

<!-- UsageSnippet language="java" operationID="createAdGroup" method="post" path="/adgroup" -->
```java
package hello.world;

import com.thetradedesk.workflows.Workflows;
import com.thetradedesk.workflows.models.components.*;
import com.thetradedesk.workflows.models.errors.ProblemDetailsException;
import com.thetradedesk.workflows.models.operations.CreateAdGroupResponse;
import java.lang.Exception;
import java.util.List;
import java.util.Optional;
import org.openapitools.jackson.nullable.JsonNullable;

public class Application {

    public static void main(String[] args) throws ProblemDetailsException, Exception {

        Workflows sdk = Workflows.builder()
                .ttdAuth(System.getenv().getOrDefault("WORKFLOWS_TTD_AUTH", ""))
            .build();

        AdGroupCreateWorkflowInputWithValidation req = AdGroupCreateWorkflowInputWithValidation.builder()
                .primaryInput(AdGroupCreateWorkflowPrimaryInput.builder()
                    .name("<value>")
                    .channel(AdGroupChannel.DISPLAY)
                    .funnelLocation(AdGroupFunnelLocation.CONSIDERATION)
                    .isEnabled(false)
                    .description("twine from gosh poor safely editor astride vice lost and")
                    .budget(AdGroupWorkflowBudgetInput.builder()
                        .allocationType(AllocationType.MAXIMUM)
                        .budgetInAdvertiserCurrency(3786.02)
                        .budgetInImpressions(783190L)
                        .dailyTargetInAdvertiserCurrency(9747.02)
                        .dailyTargetInImpressions(985999L)
                        .build())
                    .baseBidCPMInAdvertiserCurrency(3785.04)
                    .maxBidCPMInAdvertiserCurrency(7447.3)
                    .audienceTargeting(AdGroupWorkflowAudienceTargetingInput.builder()
                        .audienceId(StringWorkflowsOptional.builder()
                            .value("<value>")
                            .build())
                        .audienceAcceleratorExclusionsEnabled(true)
                        .audienceBoosterEnabled(true)
                        .audienceExcluderEnabled(true)
                        .audiencePredictorEnabled(false)
                        .crossDeviceVendorListForAudience(List.of(
                            107263))
                        .recencyExclusionWindowInMinutes(90062)
                        .targetTrackableUsersEnabled(true)
                        .useMcIdAsPrimary(true)
                        .build())
                    .roiGoal(AdGroupWorkflowROIGoalInput.builder()
                        .maximizeReach(true)
                        .maximizeLtvIncrementalReach(false)
                        .cpcInAdvertiserCurrency(2280.31)
                        .ctrInPercent(JsonNullable.of(null))
                        .nielsenOTPInPercent(5175.21)
                        .cpaInAdvertiserCurrency(2544.37)
                        .returnOnAdSpendPercent(8201.47)
                        .vcrInPercent(4846.08)
                        .viewabilityInPercent(JsonNullable.of(null))
                        .vcpmInAdvertiserCurrency(4649.53)
                        .cpcvInAdvertiserCurrency(313.95)
                        .miaozhenOTPInPercent(4704.1)
                        .newBuyerTargetValue(287261)
                        .build())
                    .associatedBidLists(List.of(
                        AdGroupWorkflowAssociateBidListInput.builder()
                            .bidListId("<id>")
                            .isEnabled(false)
                            .isDefaultForDimension(true)
                            .build()))
                    .creativeIds(JsonNullable.of(null))
                    .customLabels(List.of(
                        "<value 1>",
                        "<value 2>"))
                    .ownedBidLists(List.of(
                        AdGroupCreateWorkflowOwnedBidListInput.builder()
                            .name("<value>")
                            .adjustmentType(BidListAdjustmentType.INCLUSION)
                            .resolutionType(MultipleMatchResolutionType.APPLY_MINIMUM_ADJUSTMENT)
                            .dimensions(JsonNullable.of(null))
                            .bidLines(List.of(
                                BidLineCreateInput.builder()
                                    .adFormatId("<id>")
                                    .domainFragment("<value>")
                                    .universalCategoryTaxonomyId("<id>")
                                    .browser(Browser.FIREFOX)
                                    .browserId(BrowserInput.WEB_VIEW)
                                    .carrierId("<id>")
                                    .deviceModelId(619516)
                                    .deviceType(DeviceType.HOME_ASSISTANT)
                                    .geoSegmentId("<id>")
                                    .hourOfWeek(196853)
                                    .languageId(JsonNullable.of(null))
                                    .osName("<value>")
                                    .privateContractId("<id>")
                                    .recencyWindowInMinutes(Int32Range.builder()
                                        .min(310003)
                                        .max(830650)
                                        .build())
                                    .renderingContext(RenderingContext.MOBILE_OPTIMIZED_WEB)
                                    .supplyVendorId("<id>")
                                    .temperatureBucketInCelsius(DecimalRange.builder()
                                        .min(5300.13)
                                        .max(6724.65)
                                        .build())
                                    .adsTxtSellerType(AdsTxtSellerType.UNAUTHORIZED)
                                    .videoMutedState(VideoMutedState.SOMETIMES_AUTO_MUTED)
                                    .videoPlaybackType(VideoPlaybackType.INTERSTITIAL_SLIDER_FLOATING)
                                    .videoPlayerSize(VideoPlayerSize.UNKNOWN)
                                    .videoQuality(VideoQuality.PROSUMER)
                                    .videoSkippability(VideoSkippability.UNKNOWN)
                                    .factualProximityTarget(FactualProximityTargetInput.builder()
                                        .targetingCodeId(805010)
                                        .designId(285917)
                                        .build())
                                    .impressionPlacementValue(JsonNullable.of(null))
                                    .videoTruthScoreRange(DecimalRange.builder()
                                        .min(JsonNullable.of(null))
                                        .max(6170.87)
                                        .build())
                                    .videoViewabilityScoreRange(DecimalRange.builder()
                                        .min(8523.19)
                                        .max(694.2)
                                        .build())
                                    .displayViewabilityScoreRange(DecimalRange.builder()
                                        .min(3048.15)
                                        .max(8769.98)
                                        .build())
                                    .peer39LanguageId("<id>")
                                    .doubleVerifyBotAvoidanceCategory(DoubleVerifyBotAvoidance.FRAUD_NO_ADS)
                                    .contextualAppCategoryId("<id>")
                                    .publisherId("<id>")
                                    .integralViewabilityCategoryId("<id>")
                                    .integralViewabilityCategory(IntegralViewabilityInput.IN_VIEW70)
                                    .integralVideoViewabilityCategoryId("<id>")
                                    .integralVideoViewabilityCategory(IntegralVideoViewabilityInput.IN_VIEW60)
                                    .doubleVerifyViewabilityCategory(DoubleVerifyDisplayViewability.TOP50)
                                    .doubleVerifyVideoViewabilityCategory(DoubleVerifyVideoViewability.VIEWABILITY60)
                                    .peer39ViewabilityCategoryId("<id>")
                                    .peer39ViewabilityCategory(Peer39ViewabilityInput.TOP80)
                                    .videoCompletionRateScoreRange(DecimalRange.builder()
                                        .min(2081.25)
                                        .max(547.05)
                                        .build())
                                    .internetConnectionInput(InternetConnectionTypeInput.CELLULAR_NETWORK4_G)
                                    .internetConnectionTypeId(InternetConnectionTypeInput.UNKNOWN)
                                    .internetConnection(InternetConnectionType.CELLULAR_NETWORK_UNKNOWN)
                                    .rtbAsiaPageQualityCategory(RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK)
                                    .rtbAsiaVideoPageQualityCategory(RTBAsiaViewability.BLOCK_MODERATE_AND_HIGH_RISK)
                                    .supplyPathOptimizationListId(974702)
                                    .marketType(MarketTypeBidList.PMP_NOT_SPECIFIED)
                                    .weatherCondition(WeatherCondition.WIND)
                                    .frequencyAdjustment(FrequencyAdjustmentInput.builder()
                                        .counterId("<id>")
                                        .timesShown(Int32Range.builder()
                                            .min(800683)
                                            .max(874268)
                                            .build())
                                        .build())
                                    .sellerDomain("<value>")
                                    .digitalOutOfHomeVenueTypeId("<id>")
                                    .nativePlacementType(NativePlacementType.IN_FEED)
                                    .nativeContextType(NativeContextType.ARTICLE)
                                    .idiosyncraticSegment(IdiosyncraticSegment.LIGHT_TV_VIEWERS2)
                                    .tencentPageQualityCategory(TencentPageQualityInput.BLOCK_HIGH_RISK)
                                    .domainClassId(659746)
                                    .geofenceThirdPartyDataAndBrand(GeofenceThirdPartyDataAndBrandInput.builder()
                                        .dataId(434109L)
                                        .brandId(JsonNullable.of(null))
                                        .build())
                                    .genreId("<id>")
                                    .livestream(Livestream.NOT_LIVE)
                                    .productionQuality(ProductionQuality.UNKNOWN)
                                    .productionQualityId(ProductionQualityInput.PROSUMER)
                                    .contentRatingId("<id>")
                                    .contentDuration(ContentDuration.BETWEEN90_AND105_MINUTES)
                                    .qualityScoreRange(DecimalRange.builder()
                                        .min(3537.75)
                                        .max(JsonNullable.of(null))
                                        .build())
                                    .atmosphericCondition(AtmosphericCondition.LOW)
                                    .marketplaceId("<id>")
                                    .audienceReachPercentageTier(AudienceReachPercentageTier.UNKNOWN)
                                    .contentTransparency(ContentTransparency.NON_TRANSPARENT)
                                    .fullReferrerUrl(FullReferrerUrl.UNKNOWN)
                                    .likelyRefreshRate(LikelyRefreshRate.UNDER15)
                                    .rewarded(Rewarded.IS_REWARDED)
                                    .feedId(254437)
                                    .liveEventId("<id>")
                                    .liveEventTypeId("<id>")
                                    .extendedZipCodeGroupSegmentThirdPartyDataId(484608L)
                                    .contentLanguageId(JsonNullable.of(null))
                                    .adToContentRatioRange(DecimalRange.builder()
                                        .min(4649.53)
                                        .max(313.95)
                                        .build())
                                    .adsInViewRange(DecimalRange.builder()
                                        .min(4704.1)
                                        .max(JsonNullable.of(null))
                                        .build())
                                    .bidAdjustment(9049.5)
                                    .volumeControlPriority(VolumeControlPriority.TWO)
                                    .maxBid(3435.49)
                                    .build()))
                            .source(BidListSource.USER)
                            .associateBehavior(BidListAssociateBehavior.ASSOCIATE_AND_ENABLE)
                            .dimensionConfig(BidListDimensionOptionsInput.builder()
                                .geo(GeoBidListOptionsInput.builder()
                                    .locationContextType(LocationContextTypeInput.REALTIME)
                                    .build())
                                .build())
                            .isDefaultForDimension(false)
                            .build()))
                    .marketType(MarketTypeInput.PRIVATE_MARKET_ONLY)
                    .programmaticGuaranteedPrivateContractId("<id>")
                    .includeDefaultsFromCampaign(false)
                    .build())
                .campaignId("<id>")
                .advancedInput(AdGroupWorkflowAdvancedInput.builder()
                    .koaOptimizationSettings(AdGroupWorkflowKoaOptimizationSettingsInput.builder()
                        .areFutureKoaFeaturesEnabled(false)
                        .predictiveClearingEnabled(false)
                        .build())
                    .comscoreSettings(AdGroupWorkflowComscoreSettingsInput.builder()
                        .isEnabled(false)
                        .populationId(JsonNullable.of(null))
                        .demographicMemberIds(List.of(
                            959580,
                            236376))
                        .mobileDemographicMemberIds(List.of(
                            664689,
                            827980,
                            21321))
                        .build())
                    .contractTargeting(AdGroupWorkflowContractTargetingInput.builder()
                        .allowOpenMarketBiddingWhenTargetingContracts(true)
                        .build())
                    .dimensionalBiddingAutoOptimizationSettings(List.of(
                        List.of(),
                        List.of()))
                    .isUseClicksAsConversionsEnabled(false)
                    .isUseSecondaryConversionsEnabled(false)
                    .nielsenTrackingAttributes(AdGroupWorkflowNielsenTrackingAttributesInput.builder()
                        .gender(TargetingGenderInput.MALE)
                        .startAge(TargetingStartAgeInput.TWENTY_FIVE)
                        .endAge(TargetingEndAgeInput.SEVENTEEN)
                        .countries(List.of(
                            "<value 1>",
                            "<value 2>",
                            "<value 3>"))
                        .enhancedReportingOption(EnhancedNielsenReportingOptionsInput.SITE)
                        .build())
                    .newFrequencyConfigs(List.of(
                        AdGroupWorkflowNewFrequencyConfigInput.builder()
                            .counterName(Optional.empty())
                            .frequencyCap(375286)
                            .frequencyGoal(534735)
                            .resetIntervalInMinutes(788122)
                            .build()))
                    .inventoryTargeting(AdGroupWorkflowInventoryTargetingInput.builder()
                        .dealGroupIdsToInclude(List.of(
                            "<value 1>",
                            "<value 2>",
                            "<value 3>"))
                        .dealGroupIdsToExclude(List.of(
                            "<value 1>",
                            "<value 2>",
                            "<value 3>"))
                        .dealIdsToExclude(List.of(
                            117039L,
                            278677L,
                            217940L))
                        .dealIdsToInclude(JsonNullable.of(null))
                        .includeDefaultOnDeals(true)
                        .build())
                    .isNonDecisioned(true)
                    .flights(List.of(
                        AdGroupWorkflowFlightInput.builder()
                            .campaignFlightId(874887L)
                            .allocationType(AllocationType.MAXIMUM)
                            .budgetInAdvertiserCurrency(4070.96)
                            .budgetInImpressions(901477L)
                            .dailyTargetInAdvertiserCurrency(5847.35)
                            .dailyTargetInImpressions(257517L)
                            .build()))
                    .callerSource("<value>")
                    .build())
                .validateInputOnly(true)
                .build();

        CreateAdGroupResponse res = sdk.adGroup().createAdGroup()
                .request(req)
                .call();

        if (res.adGroupPayload().isPresent()) {
            System.out.println(res.adGroupPayload().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [AdGroupCreateWorkflowInputWithValidation](../../models/shared/AdGroupCreateWorkflowInputWithValidation.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[CreateAdGroupResponse](../../models/operations/CreateAdGroupResponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| models/errors/ProblemDetailsException | 400, 403                              | application/json                      |
| models/errors/APIException            | 4XX, 5XX                              | \*/\*                                 |

## updateAdGroup

Only the fields provided in the request payload will be updated.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAdGroup" method="patch" path="/adgroup" -->
```java
package hello.world;

import com.thetradedesk.workflows.Workflows;
import com.thetradedesk.workflows.models.components.*;
import com.thetradedesk.workflows.models.errors.ProblemDetailsException;
import com.thetradedesk.workflows.models.operations.UpdateAdGroupResponse;
import java.lang.Exception;
import java.util.List;
import org.openapitools.jackson.nullable.JsonNullable;

public class Application {

    public static void main(String[] args) throws ProblemDetailsException, Exception {

        Workflows sdk = Workflows.builder()
                .ttdAuth(System.getenv().getOrDefault("WORKFLOWS_TTD_AUTH", ""))
            .build();

        AdGroupUpdateWorkflowInputWithValidation req = AdGroupUpdateWorkflowInputWithValidation.builder()
                .id("<id>")
                .primaryInput(AdGroupUpdateWorkflowPrimaryInput.builder()
                    .isEnabled(JsonNullable.of(null))
                    .description("likely upliftingly league that finally after owlishly when furthermore brush")
                    .budget(AdGroupWorkflowBudgetInput.builder()
                        .allocationType(AllocationType.MAXIMUM)
                        .budgetInAdvertiserCurrency(2166.43)
                        .budgetInImpressions(508947L)
                        .dailyTargetInAdvertiserCurrency(5830.53)
                        .dailyTargetInImpressions(377823L)
                        .build())
                    .baseBidCPMInAdvertiserCurrency(1710.9)
                    .maxBidCPMInAdvertiserCurrency(1926.83)
                    .audienceTargeting(AdGroupWorkflowAudienceTargetingInput.builder()
                        .audienceId(StringWorkflowsOptional.builder()
                            .value("<value>")
                            .build())
                        .audienceAcceleratorExclusionsEnabled(false)
                        .audienceBoosterEnabled(true)
                        .audienceExcluderEnabled(true)
                        .audiencePredictorEnabled(true)
                        .crossDeviceVendorListForAudience(List.of(
                            774064,
                            165155,
                            542528))
                        .recencyExclusionWindowInMinutes(740341)
                        .targetTrackableUsersEnabled(false)
                        .useMcIdAsPrimary(true)
                        .build())
                    .roiGoal(AdGroupWorkflowROIGoalInput.builder()
                        .maximizeReach(false)
                        .maximizeLtvIncrementalReach(false)
                        .cpcInAdvertiserCurrency(1146.61)
                        .ctrInPercent(3063.1)
                        .nielsenOTPInPercent(411.57)
                        .cpaInAdvertiserCurrency(JsonNullable.of(null))
                        .returnOnAdSpendPercent(7161.01)
                        .vcrInPercent(5983.85)
                        .viewabilityInPercent(9094.92)
                        .vcpmInAdvertiserCurrency(1135.94)
                        .cpcvInAdvertiserCurrency(6372.45)
                        .miaozhenOTPInPercent(8405.28)
                        .newBuyerTargetValue(JsonNullable.of(null))
                        .build())
                    .customLabels(List.of(
                        "<value 1>",
                        "<value 2>",
                        "<value 3>"))
                    .associatedBidLists(List.of(
                        AdGroupWorkflowAssociateBidListInput.builder()
                            .bidListId("<id>")
                            .isEnabled(true)
                            .isDefaultForDimension(true)
                            .build()))
                    .bidListsToAddOrUpdate(List.of(
                        AdGroupWorkflowAssociateBidListInput.builder()
                            .bidListId("<id>")
                            .isEnabled(false)
                            .isDefaultForDimension(true)
                            .build()))
                    .bidListIdsToRemove(JsonNullable.of(null))
                    .creativeIds(List.of(
                        "<value 1>",
                        "<value 2>",
                        "<value 3>"))
                    .creativeIdsToAdd(List.of(
                        "<value 1>",
                        "<value 2>",
                        "<value 3>"))
                    .creativeIdsToRemove(JsonNullable.of(null))
                    .name("<value>")
                    .channel(AdGroupChannel.NATIVE)
                    .funnelLocation(AdGroupFunnelLocation.CONVERSION)
                    .marketType(MarketTypeInput.OPEN_MARKET)
                    .build())
                .advancedInput(AdGroupWorkflowAdvancedInput.builder()
                    .koaOptimizationSettings(AdGroupWorkflowKoaOptimizationSettingsInput.builder()
                        .areFutureKoaFeaturesEnabled(false)
                        .predictiveClearingEnabled(true)
                        .build())
                    .comscoreSettings(AdGroupWorkflowComscoreSettingsInput.builder()
                        .isEnabled(false)
                        .populationId(935670)
                        .demographicMemberIds(List.of(
                            873274,
                            940674,
                            350994))
                        .mobileDemographicMemberIds(List.of(
                            572403,
                            872508,
                            141651))
                        .build())
                    .contractTargeting(AdGroupWorkflowContractTargetingInput.builder()
                        .allowOpenMarketBiddingWhenTargetingContracts(true)
                        .build())
                    .dimensionalBiddingAutoOptimizationSettings(List.of(
                        List.of(
                            DimensionalBiddingDimensions.HAS_CONTENT_LIVESTREAM)))
                    .isUseClicksAsConversionsEnabled(false)
                    .isUseSecondaryConversionsEnabled(false)
                    .nielsenTrackingAttributes(AdGroupWorkflowNielsenTrackingAttributesInput.builder()
                        .gender(TargetingGenderInput.FEMALE)
                        .startAge(TargetingStartAgeInput.FIFTY_FIVE)
                        .endAge(TargetingEndAgeInput.SIXTY_FOUR_PLUS)
                        .countries(List.of(
                            "<value 1>",
                            "<value 2>"))
                        .enhancedReportingOption(EnhancedNielsenReportingOptionsInput.NONE)
                        .build())
                    .newFrequencyConfigs(List.of(
                        AdGroupWorkflowNewFrequencyConfigInput.builder()
                            .counterName("<value>")
                            .frequencyCap(685969)
                            .frequencyGoal(448470)
                            .resetIntervalInMinutes(577492)
                            .build()))
                    .inventoryTargeting(AdGroupWorkflowInventoryTargetingInput.builder()
                        .dealGroupIdsToInclude(List.of(
                            "<value 1>"))
                        .dealGroupIdsToExclude(List.of(
                            "<value 1>",
                            "<value 2>",
                            "<value 3>"))
                        .dealIdsToExclude(List.of(
                            624775L,
                            110078L,
                            170675L))
                        .dealIdsToInclude(JsonNullable.of(null))
                        .includeDefaultOnDeals(false)
                        .build())
                    .isNonDecisioned(JsonNullable.of(null))
                    .flights(List.of(
                        AdGroupWorkflowFlightInput.builder()
                            .campaignFlightId(528311L)
                            .allocationType(AllocationType.MINIMUM)
                            .budgetInAdvertiserCurrency(5325.23)
                            .budgetInImpressions(876101L)
                            .dailyTargetInAdvertiserCurrency(44.58)
                            .dailyTargetInImpressions(815686L)
                            .build()))
                    .callerSource(JsonNullable.of(null))
                    .build())
                .validateInputOnly(false)
                .build();

        UpdateAdGroupResponse res = sdk.adGroup().updateAdGroup()
                .request(req)
                .call();

        if (res.adGroupPayload().isPresent()) {
            System.out.println(res.adGroupPayload().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                   | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                   | [AdGroupUpdateWorkflowInputWithValidation](../../models/shared/AdGroupUpdateWorkflowInputWithValidation.md) | :heavy_check_mark:                                                                                          | The request object to use for the request.                                                                  |

### Response

**[UpdateAdGroupResponse](../../models/operations/UpdateAdGroupResponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| models/errors/ProblemDetailsException | 400, 403                              | application/json                      |
| models/errors/APIException            | 4XX, 5XX                              | \*/\*                                 |

## archiveAdGroups

**NOTE**: Once archived, ad groups cannot be un-archived.

### Example Usage

<!-- UsageSnippet language="java" operationID="archiveAdGroups" method="post" path="/adgroup/archive" -->
```java
package hello.world;

import com.thetradedesk.workflows.Workflows;
import com.thetradedesk.workflows.models.errors.ProblemDetailsException;
import com.thetradedesk.workflows.models.operations.ArchiveAdGroupsResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws ProblemDetailsException, Exception {

        Workflows sdk = Workflows.builder()
                .ttdAuth(System.getenv().getOrDefault("WORKFLOWS_TTD_AUTH", ""))
            .build();

        ArchiveAdGroupsResponse res = sdk.adGroup().archiveAdGroups()
                .forceArchive(false)
                .requestBody(List.of(
                    "<value 1>",
                    "<value 2>"))
                .call();

        if (res.strings().isPresent()) {
            System.out.println(res.strings().get());
        }
    }
}
```

### Parameters

| Parameter            | Type                 | Required             | Description          |
| -------------------- | -------------------- | -------------------- | -------------------- |
| `forceArchive`       | *Optional\<Boolean>* | :heavy_minus_sign:   | N/A                  |
| `requestBody`        | List\<*String*>      | :heavy_minus_sign:   | N/A                  |

### Response

**[ArchiveAdGroupsResponse](../../models/operations/ArchiveAdGroupsResponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| models/errors/ProblemDetailsException | 400, 403                              | application/json                      |
| models/errors/APIException            | 4XX, 5XX                              | \*/\*                                 |

## createAdGroupsJob

Submit a job to create multiple new ad groups

### Example Usage

<!-- UsageSnippet language="java" operationID="createAdGroupsJob" method="post" path="/standardjob/adgroup/bulk" -->
```java
package hello.world;

import com.thetradedesk.workflows.Workflows;
import com.thetradedesk.workflows.models.components.AdGroupBulkCreateWorkflowInputWithValidation;
import com.thetradedesk.workflows.models.components.WorkflowCallbackInput;
import com.thetradedesk.workflows.models.errors.ProblemDetailsException;
import com.thetradedesk.workflows.models.operations.CreateAdGroupsJobResponse;
import java.lang.Exception;
import java.util.List;
import java.util.Map;

public class Application {

    public static void main(String[] args) throws ProblemDetailsException, Exception {

        Workflows sdk = Workflows.builder()
                .ttdAuth(System.getenv().getOrDefault("WORKFLOWS_TTD_AUTH", ""))
            .build();

        AdGroupBulkCreateWorkflowInputWithValidation req = AdGroupBulkCreateWorkflowInputWithValidation.builder()
                .input(List.of())
                .validateInputOnly(false)
                .callbackInput(WorkflowCallbackInput.builder()
                    .callbackUrl("https://fantastic-daughter.biz/")
                    .callbackHeaders(Map.ofEntries(
                        Map.entry("key", "<value>"),
                        Map.entry("key1", "<value>"),
                        Map.entry("key2", "<value>")))
                    .build())
                .build();

        CreateAdGroupsJobResponse res = sdk.adGroup().createAdGroupsJob()
                .request(req)
                .call();

        if (res.standardJobSubmitResponse().isPresent()) {
            System.out.println(res.standardJobSubmitResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                           | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                           | [AdGroupBulkCreateWorkflowInputWithValidation](../../models/shared/AdGroupBulkCreateWorkflowInputWithValidation.md) | :heavy_check_mark:                                                                                                  | The request object to use for the request.                                                                          |

### Response

**[CreateAdGroupsJobResponse](../../models/operations/CreateAdGroupsJobResponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| models/errors/ProblemDetailsException | 400, 403                              | application/json                      |
| models/errors/APIException            | 4XX, 5XX                              | \*/\*                                 |

## updateAdGroupsJob

Only the fields provided in the request payload for each specific ad group will be updated.

### Example Usage

<!-- UsageSnippet language="java" operationID="updateAdGroupsJob" method="patch" path="/standardjob/adgroup/bulk" -->
```java
package hello.world;

import com.thetradedesk.workflows.Workflows;
import com.thetradedesk.workflows.models.components.*;
import com.thetradedesk.workflows.models.errors.ProblemDetailsException;
import com.thetradedesk.workflows.models.operations.UpdateAdGroupsJobResponse;
import java.lang.Exception;
import java.util.List;
import org.openapitools.jackson.nullable.JsonNullable;

public class Application {

    public static void main(String[] args) throws ProblemDetailsException, Exception {

        Workflows sdk = Workflows.builder()
                .ttdAuth(System.getenv().getOrDefault("WORKFLOWS_TTD_AUTH", ""))
            .build();

        AdGroupBulkUpdateWorkflowInputWithValidation req = AdGroupBulkUpdateWorkflowInputWithValidation.builder()
                .input(List.of(
                    AdGroupUpdateWorkflowInput.builder()
                        .id("<id>")
                        .primaryInput(AdGroupUpdateWorkflowPrimaryInput.builder()
                            .isEnabled(false)
                            .description("stealthily miserable imaginary er since athwart er blah marten")
                            .budget(AdGroupWorkflowBudgetInput.builder()
                                .allocationType(AllocationType.MINIMUM)
                                .budgetInAdvertiserCurrency(5440.47)
                                .budgetInImpressions(JsonNullable.of(null))
                                .dailyTargetInAdvertiserCurrency(6251.13)
                                .dailyTargetInImpressions(931411L)
                                .build())
                            .baseBidCPMInAdvertiserCurrency(188.02)
                            .maxBidCPMInAdvertiserCurrency(6077.98)
                            .audienceTargeting(AdGroupWorkflowAudienceTargetingInput.builder()
                                .audienceId(StringWorkflowsOptional.builder()
                                    .value("<value>")
                                    .build())
                                .audienceAcceleratorExclusionsEnabled(true)
                                .audienceBoosterEnabled(true)
                                .audienceExcluderEnabled(false)
                                .audiencePredictorEnabled(false)
                                .crossDeviceVendorListForAudience(List.of(
                                    27262))
                                .recencyExclusionWindowInMinutes(676417)
                                .targetTrackableUsersEnabled(true)
                                .useMcIdAsPrimary(true)
                                .build())
                            .roiGoal(AdGroupWorkflowROIGoalInput.builder()
                                .maximizeReach(false)
                                .maximizeLtvIncrementalReach(true)
                                .cpcInAdvertiserCurrency(JsonNullable.of(null))
                                .ctrInPercent(2972.79)
                                .nielsenOTPInPercent(4206.38)
                                .cpaInAdvertiserCurrency(JsonNullable.of(null))
                                .returnOnAdSpendPercent(842.94)
                                .vcrInPercent(6307.13)
                                .viewabilityInPercent(9286.78)
                                .vcpmInAdvertiserCurrency(8251.2)
                                .cpcvInAdvertiserCurrency(4502.77)
                                .miaozhenOTPInPercent(2362.43)
                                .newBuyerTargetValue(240391)
                                .build())
                            .customLabels(List.of(
                                "<value 1>",
                                "<value 2>",
                                "<value 3>"))
                            .associatedBidLists(List.of(
                                AdGroupWorkflowAssociateBidListInput.builder()
                                    .bidListId("<id>")
                                    .isEnabled(true)
                                    .isDefaultForDimension(true)
                                    .build()))
                            .bidListsToAddOrUpdate(List.of(
                                AdGroupWorkflowAssociateBidListInput.builder()
                                    .bidListId("<id>")
                                    .isEnabled(true)
                                    .isDefaultForDimension(false)
                                    .build()))
                            .bidListIdsToRemove(List.of(
                                "<value 1>",
                                "<value 2>",
                                "<value 3>"))
                            .creativeIds(List.of(
                                "<value 1>"))
                            .creativeIdsToAdd(List.of(
                                "<value 1>",
                                "<value 2>",
                                "<value 3>"))
                            .creativeIdsToRemove(List.of(
                                "<value 1>",
                                "<value 2>",
                                "<value 3>"))
                            .name("<value>")
                            .channel(AdGroupChannel.TV)
                            .funnelLocation(AdGroupFunnelLocation.NONE)
                            .marketType(MarketTypeInput.OPEN_MARKET)
                            .build())
                        .advancedInput(AdGroupWorkflowAdvancedInput.builder()
                            .koaOptimizationSettings(AdGroupWorkflowKoaOptimizationSettingsInput.builder()
                                .areFutureKoaFeaturesEnabled(true)
                                .predictiveClearingEnabled(false)
                                .build())
                            .comscoreSettings(AdGroupWorkflowComscoreSettingsInput.builder()
                                .isEnabled(true)
                                .populationId(907569)
                                .demographicMemberIds(JsonNullable.of(null))
                                .mobileDemographicMemberIds(List.of(
                                    169306,
                                    568551))
                                .build())
                            .contractTargeting(AdGroupWorkflowContractTargetingInput.builder()
                                .allowOpenMarketBiddingWhenTargetingContracts(true)
                                .build())
                            .dimensionalBiddingAutoOptimizationSettings(List.of(
                                List.of(
                                    DimensionalBiddingDimensions.HAS_FREQUENCY_ADJUSTMENT_ID)))
                            .isUseClicksAsConversionsEnabled(true)
                            .isUseSecondaryConversionsEnabled(true)
                            .nielsenTrackingAttributes(AdGroupWorkflowNielsenTrackingAttributesInput.builder()
                                .gender(TargetingGenderInput.FEMALE)
                                .startAge(TargetingStartAgeInput.FORTY_FIVE)
                                .endAge(TargetingEndAgeInput.THIRTY_FOUR)
                                .countries(List.of(
                                    "<value 1>",
                                    "<value 2>"))
                                .enhancedReportingOption(EnhancedNielsenReportingOptionsInput.AUDIENCE)
                                .build())
                            .newFrequencyConfigs(List.of(
                                AdGroupWorkflowNewFrequencyConfigInput.builder()
                                    .counterName("<value>")
                                    .frequencyCap(25438)
                                    .frequencyGoal(637221)
                                    .resetIntervalInMinutes(375296)
                                    .build()))
                            .inventoryTargeting(AdGroupWorkflowInventoryTargetingInput.builder()
                                .dealGroupIdsToInclude(List.of(
                                    "<value 1>",
                                    "<value 2>",
                                    "<value 3>"))
                                .dealGroupIdsToExclude(List.of(
                                    "<value 1>",
                                    "<value 2>"))
                                .dealIdsToExclude(List.of(
                                    849888L,
                                    396688L,
                                    733994L))
                                .dealIdsToInclude(List.of(
                                    690107L))
                                .includeDefaultOnDeals(false)
                                .build())
                            .isNonDecisioned(false)
                            .flights(JsonNullable.of(null))
                            .callerSource("<value>")
                            .build())
                        .build()))
                .validateInputOnly(true)
                .callbackInput(WorkflowCallbackInput.builder()
                    .callbackUrl("https://winged-bathhouse.net")
                    .callbackHeaders(JsonNullable.of(null))
                    .build())
                .build();

        UpdateAdGroupsJobResponse res = sdk.adGroup().updateAdGroupsJob()
                .request(req)
                .call();

        if (res.standardJobSubmitResponse().isPresent()) {
            System.out.println(res.standardJobSubmitResponse().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                           | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                           | [AdGroupBulkUpdateWorkflowInputWithValidation](../../models/shared/AdGroupBulkUpdateWorkflowInputWithValidation.md) | :heavy_check_mark:                                                                                                  | The request object to use for the request.                                                                          |

### Response

**[UpdateAdGroupsJobResponse](../../models/operations/UpdateAdGroupsJobResponse.md)**

### Errors

| Error Type                            | Status Code                           | Content Type                          |
| ------------------------------------- | ------------------------------------- | ------------------------------------- |
| models/errors/ProblemDetailsException | 400, 403                              | application/json                      |
| models/errors/APIException            | 4XX, 5XX                              | \*/\*                                 |