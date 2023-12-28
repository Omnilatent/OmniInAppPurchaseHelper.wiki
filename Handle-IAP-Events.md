```
using Omnilatent.AdsMediation.Example;
using Omnilatent.InAppPurchase;
using System;
using System.Collections;
using System.Collections.Generic;
using JacatGames.UserSaveData;
using Omnilatent.ScenesManager;
using Omnilatent.Utils;
using UnityEngine;
using UnityEngine.Purchasing;

public class HandleIAPEvent : MonoBehaviour
{
    private void Awake()
    {
        InAppPurchaseHelper.persistentOnPurchaseCompleteCallback += OnPurchaseComplete;
        InAppPurchaseHelper.onPurchaseStart += OnPurchaseStart;
        InAppPurchaseHelper.onToggleLoading += OnToggleLoading;
        InAppPurchaseHelper.onLogError += LogEvent;
        InAppPurchaseHelper.onLogEvent += LogEvent;
        InAppPurchaseHelper.onLogException += LogException;
    }

    private void OnToggleLoading(bool isLoading)
    {
        if (isLoading) { LoadingAnywhere.Show(); }
        else { LoadingAnywhere.Hide(); }
    }

    private void OnPurchaseStart(string productId)
    {
        ToggleShowAdOnResume(false);
    }

    private void OnPurchaseComplete(PurchaseResultArgs resultArgs)
    {
        ToggleShowAdOnResume(true);
        if (!resultArgs.isSuccess)
        {
            Manager.Add(PopupController.POPUP_SCENE_NAME,
                new PopupData(PopupType.OK, $"{resultArgs.message} {resultArgs.reason}"));
            return;
        }
        else { PayoutPurchase(resultArgs); }
    }

    void PayoutPurchase(PurchaseResultArgs args)
    {
        var productData = IAPProcessor.GetProductData(args.productID);

        for (int i = 0; i < productData.payouts.Length; i++)
        {
            Payout payout = productData.payouts[i];
            if (payout.PayoutType == PayoutTypeEnum.Currency)
            {
                //User.AddGems(payout.quantity);
            }
            else if (payout.PayoutType == PayoutTypeEnum.Item)
            {
                //User.AddHint(payout.quantity);
            }
            else if (payout.PayoutType == PayoutTypeEnum.Other)
            {
            }
            else if (payout.PayoutType == PayoutTypeEnum.NoAds)
            {
                PlayerPrefs.SetInt(IAPProcessor.PREF_NO_ADS, 1);
                PlayerPrefs.Save();
                IAPProcessor.SetupNoAds();
                AdsManager.Instance.HideBanner();
            }
        }

        UserIap.OnDailyPackBuy(args.productID);
        UserInventory.callbackOnPurchase?.Invoke(args.productID);
    }

    void ToggleShowAdOnResume(bool value)
    {
#if OMNILATENT_ADS_MANAGER
        Omnilatent.AdsMediation.ShowAdOnAppResume.overrideShowAdOnResume = value;
#endif
    }

    private void LogException(Exception e)
    {
        FirebaseManager.LogException(e);
    }

    private void LogEvent(string eventname, string eventparameter, string message)
    {
        FirebaseManager.LogEvent(eventname, eventparameter, message);
    }
}
```