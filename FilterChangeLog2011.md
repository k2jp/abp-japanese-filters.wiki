# 2011年の更新履歴(ChangeLog in 2011)
  * [今月の更新履歴（ChangeLog of the month）](https://github.com/k2jp/abp-japanese-filters/wiki/FilterChangeLog)
  * [その他、更新履歴等（Other changelog, etc）](https://github.com/k2jp/abp-japanese-filters/wiki)

|**更新日 (Update)**|**内容 (Detail)**|
|:---------------------|:------------------|
|2011-12-31            |サードパーティのトラッキングをブロック（Block third party trackings.）<br />● `|``|`gameforge.de`^``$`third-party<br />● /grack.`$`script|
|2011-12-31            |ポップアップランディングページとその発生源をブロック（Block pupup landing page and its source.）<br />● `|``|`sweet-adult.com`^``$`popup<br />● `|`http:`$`popup,image,~image,domain=bitshare.com`|`emule-island.ru`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`un-lien.fr`|`veoh.com`|`yourlib.net -> `|`http:`$`popup,image,~image,domain=bitshare.com`|`emule-island.ru`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`un-lien.fr`|`veoh.com`|`xvideos.com`|`yourlib.net|
|2011-12-31            |パラノイドフィルタ購読でサードパーティのライブチャットをブロック（Block third-party Live Chat with the Paranoid subscription.）<br />● `|``|`boldchat.com`^``$`third-party|
|2011-12-31            |連結されたスクリプトの一部が広告であった為、他のスクリプトまで巻き込まれてブロックされてしまう不具合をホワイトリストに追加で回避（Added whitelist to avoid a false positive repoted via Issue Report.）<br />● `@``@``|``|`mapion.co.jp/f/filejoin?|
|2011-12-30            |広告をブロック（Block ADs.）<br />● /ads2-<br />● /ads2.<br />● /ads2/`*`<br />● /ads2?<br />● /ads2`_`|
|2011-12-30            |teasernet.com/teasernet.ru の別名ドメインをブロック（Block an alias domain of teasernet.com/teasernet.ru .）<br />● `|``|`impromot.com`^`<br />● `|``|`lachest.com`^`<br />● `|``|`loneday.com`^`<br />● `|``|`dafferes.com`^`|
|2011-12-30            |サードパーティの [悪名高い](http://www.siteadvisor.com/sites/wt-rotator.net) トラッキングをブロック。wt-rotator.TLD バリエーションの１つ（Block third-party [notorious](http://www.siteadvisor.com/sites/wt-rotator.net) trackings. Another wt-rotator.TLD .）<br />● `|``|`wt-rotator.net`^`|
|2011-12-30            |サードパーティのポルノ系バナー広告をブロック（Block third-party porno banner ADs.）<br />● `|``|`virtuagirlhd.com`^``$`third-party|
|2011-12-30            |サードパーティの [悪名高い](http://www.mywot.com/en/scorecard/estara.com) ポップアップスクリプトをブロック（Block third-party [notorious](http://www.mywot.com/en/scorecard/estara.com) popup scripts.）<br />● `|``|`estara.com`^`|
|2011-12-30            |liwio.com のサードパーティトラッキング生成スクリプトをブロック（Block third-party tracking generators produced by liwio.com .）<br />● `|``|`liwiosarl.appspot.com`^`|
|2011-12-30            |サードパーティの [悪名高い](http://www.mywot.com/en/scorecard/assurland.com) スパムバタイジングをブロック（Block third-party [notorious](http://www.mywot.com/en/scorecard/assurland.com) spamvertising.）<br />● `|``|`assurland.com`^``$`third-party|
|2011-12-30            |サードパーティの広告、トラッキング、ビンゴをブロック（Block third-party AD, tracking or bingo.）<br />● `|``|`seagulltracer.com`^``$`third-party|
|2011-12-29            |広告付きビデオをブロック（Block third-party videos with ADs.）<br />● `|``|`performgroup.com`^``$`third-party|
|2011-12-29            |広告をブロック（Block ADs.）<br />● /adcount.|
|2011-12-29            |178.com で発生する不具合を回避するため、否定条件を追加（Added negative condition to avoid false positive found at 178.com, reported via Issue Report.）<br />● ~vmware.com`#``#``*`[class`^`="ad-"]:not(body):not(input):not(.ad-wallpaper) -> ~vmware.com`#``#``*`[class`^`="ad-"]:not(body):not(input):not(.ad-bg):not(.ad-wallpaper)|
|2011-12-29            |live.nicovideo.jp で URL のパラメータに "`_`ad`_`" が含まれているため発生する不具合を回避するためホワイトリストに追加（Added whitelist to avoid false positives with url parameters including "`_`ad`_`" at live.nicovideo.jp, reported via Issue Report.）<br />● `@``@``|``|`api.nicodic.jp/page.exist/`_``_`nicopedia`_`api`_``*``_`AD`_``*`%AD%|
|2011-12-29            |Ameblo の不適切なスキン名が原因で発生する不具合を回避するためホワイトリストに追加（Added whitelist to avoid false positives with Ameblo skin named "colors`_`ad", reported via Issue Report.）<br />● `@``@``|``|`ameba.jp/p`_`skin/colors`_`ad/|
|2011-12-29            |不要になったホワイトリストを削除（Eliminated whitelist.）<br />● ~~`@``@``|`http:`*`.ad.`$`domain=ad.jp~~<br />● `@``@``|`https:`*`.ad.`$`domain=ad.jp|
|2011-12-29            |ad.jp と衝突していたフィルタをコメントアウト（Commented out conflicting filters with domain name like sample.ad.jp.）<br />● `|`http:`*`.ad. -> ! `|`http:`*`.ad.<br />● `|`https:`*`.ad. -> ! `|`https:`*`.ad.|
|2011-12-29            |サードパーティのオーバーレイ入力フォームのようなスパムバタイジングをブロック（Block third-party spamvertisings like imput form overlay.）<br />● `|``|`static2img.com`^`|
|2011-12-29            |[悪名高い１](http://www.mywot.com/en/scorecard/benaughty.com) [悪名高い２](http://www.siteadvisor.com/sites/benaughty.com/msgpage) サードパーティのデート広告をブロック（Block third-party [notorious1](http://www.mywot.com/en/scorecard/benaughty.com) [notorious2](http://www.siteadvisor.com/sites/benaughty.com/msgpage) dating ADs.）<br />● `|``|`benaughty.com`^``$`third-party|
|2011-12-29            |アフィリエイト広告で使われる affili.net の別名ドメインをブロック（Block an alias domain of affili.net, which is used for affiliate ADs.）<br />● `|``|`reussissonsensemble.fr`^`|
|2011-12-29            |パラノイドフィルタ購読でバナー広告をブロック（Block third-party banner ADs with the Paranoid subscription.）<br />● -banners-`$`third-party<br />● -banners.`$`third-party<br />● -banners/`$`third-party<br />● -banners?`$`third-party<br />● -banners`_``$`third-party<br />● .banners-`$`third-party<br />● .banners.`$`third-party<br />● .banners/`$`third-party<br />● .banners?`$`third-party<br />● .banners`_``$`third-party<br />● /banners-`$`third-party<br />● /banners.`$`third-party<br />● /banners/`*``$`third-party<br />● /banners?`$`third-party<br />● /banners`_``$`third-party<br />● `_`banners-`$`third-party<br />● `_`banners.`$`third-party<br />● `_`banners/`$`third-party<br />● `_`banners?`$`third-party<br />● `_`banners`_``$`third-party|
|2011-12-29            |広告をブロック（Block ADs.）<br />● /promotions-<br />● /promotions.<br />● /promotions/`*`<br />● /promotions?<br />● /promotions`_`|
|2011-12-29            |重複するフィルタをコメントアウト（Commented out duplicated filters.）<br />● /popup/promotion- -> ! /popup/promotion-<br />● /popup/promotion. -> ! /popup/promotion.<br />● /popup/promotion/`*` -> ! /popup/promotion/`*`<br />● /popup/promotion? -> ! /popup/promotion?<br />● /popup/promotion`_` -> ! /popup/promotion`_`|
|2011-12-29            |Flash クッキーをブロック（Block flash cookie.）<br />● `|``|`kiks.yandex.ru`^`|
|2011-12-28            |アクセス解析をブロック（Block Online Web Analytics scripts.）<br />● .owa.`$`script<br />● /owa.`$`script|
|2011-12-28            |サードパーティトラッキング生成スクリプトをブロック（Blcok third-party tracking generators.）<br />● `|``|`hurra.com`^``$`third-party<br />● /pixel2.|
|2011-12-28            |パラメータ付き 1x1 画像を使ったトラッキングに使われる comscore.com の別名ドメインをブロック（Block alias domain of comscore.com used for third-party 1x1 image trackings with parameters.）<br />● `|``|`sitestat.com`^``$`third-party|
|2011-12-28            |パラノイドフィルタ購読に移動しコメントアウトを解除（Moved to the Paranoid subscription and activated some of commented out filters.）<br />● ! ~oricomall.com`#``#``#`pr -> ~oricomall.com`#``#``#`pr<br />● `#``#``#`PR<br />● ! ~sbigroup.co.jp`#``#`.pr -> ~sbigroup.co.jp`#``#`.pr<br />● ! ~mail.google.com`#``#`.PR -> ~mail.google.com`#``#`.PR|
|2011-12-28            |.ad.jp ドメインでの不具合を回避するため、ホワイトリストを追加（Added whitelist to avoid false positives with SLD named .ad.）<br />● `@``@``|`http:`*`.ad.`$`domain=ad.jp<br />● `@``@``|`https:`*`.ad.`$`domain=ad.jp|
|2011-12-28            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`ytimg.com`^``*``_`banner.`$`image|
|2011-12-28            |admeld.com、atemda.com、googleadservices.com、doubleclick.net、360yield.com、openx.net、rubiconproject.com、yieldlab.net へのトラッキング生成スクリプトをブロック（Block tracking generators leading to admeld.com, atemda.com, googleadservices.com, doubleclick.net, 360yield.com, openx.net, rubiconproject.com and yieldlab.net .）<br />● `|``|`sociomantic.com`^``$`third-party|
|2011-12-28            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`atemda.com`^`<br />● `|``|`dapper.net`^`<br />● `|``|`veoxa.com`^``$`third-party<br />● `|``|`360yield.com`^``$`third-party<br />● `|``|`yieldlab.net`^`|
|2011-12-28            |不具合を避けるため、ドメイン例外を追加（Added a domain exception to avoid false positives.）<br />● `#``#`a[href`*`="-ads-"] -> `~`blocklistpro.com`#``#`a[href`*`="-ads-"]|
|2011-12-27            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`ac.auone-net.jp/~thumb/|
|2011-12-27            |スポンサーリンクを含むブロックを非表示（Hide a sponsored link block.）<br />● reddit.com`#``#`.organic-listing|
|2011-12-27            |広告を非表示（Hide ADs.）<br />● `#``#`.promoted|
|2011-12-26            |重複するフィルタを削除し既存のフィルタにオプションを追加（eliminated duplicated filter and adjusted existing filter, too.）<br />~~● `|``|`cloudfront.net/vis`_`opt.`$`script~~<br />● /vis`_`opt. -> /vis`_`opt.`$`script|
|2011-12-26            |パラノイドフィルタ購読でアマゾンアフィリエイトのリンク非表示フィルタを単純化してカバー範囲を広げた（Simplified Amazon affiliate link hiding filters in the Paranoid subscription for better coverage.）<br />● `#``#`a[href`*`="amazon."][href`*`="/gp/"][href`*`="&tag="][href`*`="-22&"] -> `#``#`a[href`*`="amazon."][href`*`="&tag="][href`*`="-22&"]<br />● `#``#`a[href`*`="amazon."][href`*`="/gp/"][href`*`="?tag="][href`*`="-22&"] -> `#``#`a[href`*`="amazon."][href`*`="?tag="][href`*`="-22&"]|
|2011-12-26            |静的なアフィリエイト広告とバナー広告をブロックし、テキスト広告を非表示（Block static banner ADs and hide text ADs.）<br />● `|``|`macsoft.jp/img/af/<br />● `|``|`macsoft.jp/img/Banner1/<br />● macsoft.jp`#``#`.frame<br />● macsoft.jp`#``#`.simple|
|2011-12-26            |アデレーペンギンが短縮され Ad になってブロックされていた不具合をホワイトリスト追加で回避（Added a whitelist to avoid false positives with Adelie Penguin abbreviated to Ad, reported via Issue Report.）<br />● `@``@``|``|`cloudfront.net`^``*`/animal/obj`_`animal`_``*``_`Ad|
|2011-12-26            |サードパーティの iframe バナー広告をブロック（Block third-party iframe banner ADs.）<br />● `|``|`media-clic.com`^``$`third-party|
|2011-12-26            |optincollect.com によるプライバシー情報を入力させようとする spamvertising をブロック（Block third-party spamvertising generating input forms asking for your private info, produced by optincollect.com .）<br />● `|``|`optinproject.com`^`|
|2011-12-26            |exelate.com のスクリプトが生成したトラッキング用 0x0 画像リクエストをブロック（Block third-party generated 0x0 image requests used for tracking by exelate.com .）<br />● `|``|`load.s3.amazonaws.com`^`|
|2011-12-26            |サードパーティの A/B テストを含むアクセス解析をブロック（Block third-party analytics including A/B testing.）<br />● `|``|`visualwebsiteoptimizer.com`^``$`third-party<br />● `|``|`cloudfront.net/vis`_`opt.`$`script|
|2011-12-26            |marinsoftware.com によるサードパーティの 1x1 画像及びクッキーを使ったトラッキング用ドメインをブロック（Block a third-party alias domain used for 1x1 image and cookie tracking generator produced by marinsoftware.com .）<br />● `|``|`marinsm.com`^`|
|2011-12-25            |サードパーティの [悪名高い](http://www.mywot.com/en/scorecard/edenflirt.com) 出会い系／Spamvertise ドメインをブロック（Block third-party [notorious](http://www.mywot.com/en/scorecard/edenflirt.com) dating or spamvertising domain.）<br />●  `|``|`edenflirt.com`^``$`third-party|
|2011-12-25            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`media-rendering2.com`^`|
|2011-12-25            |ポルノ系ポップアップランディングページとその発生元をブロック（Block porno popup landing pages and its source.）<br />● `|``|`the-adult-company.com`^``$`third-party -> `|``|`the-adult-company.com`^``$`third-party,popup<br />● `|`http:`$`popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`un-lien.fr`|`veoh.com`|`yourlib.net -> `|`http:`$`popup,image,~image,domain=bitshare.com`|`emule-island.ru`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`un-lien.fr`|`veoh.com`|`yourlib.net|
|2011-12-25            |ポルノ系広告の配信元をブロック（Block porno AD resources.）<br />● `|``|`wlresources.com`^`<br />● `|``|`acwebconnecting.com`^``$`third-party|
|2011-12-25            |パラノイドフィルタ購読でアクセス解析をブロック（Block tracking or analytics with the Paranoid subscription.）<br />● /stats2-<br />● /stats2.<br />● /stats2/<br />● /stats2?<br />● /stats2`_`|
|2011-12-25            |ポルノ系ポップアップランディングページとその発生元をブロック（Block porno popup landing pages and its source.）<br />● `|``|`camdefolie.com`^``$`popup, `|`http:`$`popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`un-lien.fr`|`veoh.com`|`yourlib.net -> `|`http:`$`popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`hentaiworld.fr`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`un-lien.fr`|`veoh.com`|`yourlib.net|
|2011-12-25            |オーバーレイ／モーダル広告をブロック（Block annoying overlay, in other word, modal ADs.）<br />● `|``|`sd1.fr`^`|
|2011-12-25            |広告をブロック（Block ADs.）<br />● /adcontext-<br />● /adcontext.<br />● /adcontext/`*`<br />● /adcontext?<br />● /adcontext`_`<br />● /adscontext-<br />● /adscontext.<br />● /adscontext/`*`<br />● /adscontext?<br />● /adscontext`_`<br />● /adserving-<br />● /adserving.<br />● /adserving?<br />● /adserving`_`|
|2011-12-25            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`kryter.com`^``$`third-party|
|2011-12-25            |パラノイドフィルタ購読で広告をブロック（Block ADs with the Paranoid subscription.）<br />● ?zoneid=|
|2011-12-25            |サードパーティの [悪名高い](http://www.mywot.com/en/scorecard/search123.uk.com) 広告付き検索スクリプトをブロック（Block third-party [notorious](http://www.mywot.com/en/scorecard/search123.uk.com) search scripts with ADs.）<br />● `|``|`search123.uk.com`^`|
|2011-12-25            |サードパーティの [悪名高い1](http://www.mywot.com/en/scorecard/tradedoubler.com) [悪名高い2](http://www.siteadvisor.com/sites/tradedoubler.com/msgpage) Flash 広告をブロック（Block third-party Flash ADs from [notorious1](http://www.mywot.com/en/scorecard/tradedoubler.com) [notorious2](http://www.siteadvisor.com/sites/tradedoubler.com/msgpage) domain.）<br />● `|``|`tradedoubler.com`^``$`third-party|
|2011-12-25            |当選商法のドメインをブロック（Block third-party spamvertising saying that you are our 1000000th visitor and you can get citroen....）<br />● `|``|`aldaniti.net`^``$`third-party|
|2011-12-25            |zanox.com へのバナー広告生成スクリプトをブロック（Block third-party banner AD generators, which lead to zanox.com .）<br />● `|``|`ad6media.fr`^``$`third-party|
|2011-12-25            |gunggo.com への 1x1 Flash を生成したりもするポップアップスクリプトとそのランディングページをブロック（Block a popup scritpt generating embedded 1x1 Flash leading to gunggo.com and its landing page, reported via Issue Report.）<br />● `|``|`1channel.ch/pop.`$`script<br />● `|``|`rocketgames.com`^``$`pupup|
|2011-12-25            |サードパーティの広告リクエストをブロック（Block third-party AD requests.）<br />● `|``|`accessport.jp`^``$`third-party|
|2011-12-25            |サードパーティの 1x1 画像を使ったトラッキング生成スクリプトをブロック（Block third-party tracking generators using 1x1 image.）<br />● `|``|`log.woopieapi.com`^`|
|2011-12-25            |マイクロソフトの iframe 広告をブロック（Block iframe ADs by Microsoft.）<br />● `|``|`ac2.msn.com`^`<br />● `|``|`ac3.msn.com`^`<br />● ?adunitid=|
|2011-12-25            |サードパーティのタグトラッキングをブロック（Block third-party taggings.）<br />● `|``|`dimestore.com`^`|
|2011-12-24            |冗長的なワイルドカード＊を削除（Eliminated redundant `*`.）<br />● `@``@``|``|`imdb.com`^``*`/doubleclick/`*` -> `@``@``|``|`imdb.com`^``*`/doubleclick/<br />● &adsource/`*` -> &adsource/<br />● ?adsource/`*` -> ?adsource/<br />● `_`AdPlugin/`*` -> `_`AdPlugin/<br />● `_`adsource/`*` -> `_`adsource/<br />● `_`beacon/`*` -> `_`beacon/<br />● `_`google`_`afc/`*` -> `_`google`_`afc/<br />● `_`iframeBanner/`*` -> `_`iframeBanner/|
|2011-12-24            |タイアップ広告をブロック（Block tie-up ADs.）<br />● /tieup-<br />● /tieup.<br />● /tieup/`*`<br />● /tieup.<br />● /tieup.|
|2011-12-24            |サードパーティのアフィリエイト広告をブロック（Block third-party affiliates.）<br />● `|``|`cross-a.net`^``$`third-party|
|2011-12-24            |サードパーティのバナー広告をパラノイドフィルタ購読でブロック（Block third-party banners with the Paranoid subscription.）<br />● -bnr-`$`third-party<br />● -bnr.`$`third-party<br />● -bnr/`$`third-party<br />● -bnr?`$`third-party<br />● -bnr`_``$`third-party<br />● -banner-`$`third-party<br />● -banner.`$`third-party<br />● -banner/`$`third-party<br />● -banner?`$`third-party<br />● -banner`_``$`third-party<br />● .bnr-`$`third-party<br />● .bnr.`$`third-party<br />● .bnr/`$`third-party<br />● .bnr?`$`third-party<br />● .bnr`_``$`third-party<br />● .banner-`$`third-party<br />● .banner.`$`third-party<br />● .banner/`$`third-party<br />● .banner?`$`third-party<br />● .banner`_``$`third-party<br />● /bnr-`$`third-party<br />● /bnr.`$`third-party<br />● /bnr/`*``$`third-party<br />● /bnr?`$`third-party<br />● /bnr`_``$`third-party<br />● /banner-`$`third-party<br />● /banner.`$`third-party<br />● /banner/`*``$`third-party<br />● /banner?`$`third-party<br />● /banner`_``$`third-party<br />● `_`bnr-`$`third-party<br />● `_`bnr.`$`third-party<br />● `_`bnr/`$`third-party<br />● `_`bnr?`$`third-party<br />● `_`bnr`_``$`third-party<br />● `_`banner-`$`third-party<br />● `_`banner.`$`third-party<br />● `_`banner/`$`third-party<br />● `_`banner?`$`third-party<br />● `_`banner`_``$`third-party|
|2011-12-24            |サードパーティのアフィリエイト広告をブロック（Block third-party affiliates.）<br />● /afiriate-`$`third-party<br />● /afiriate.`$`third-party<br />● /afiriate/`*``$`third-party<br />● /afiriate?`$`third-party<br />● /afiriate`_``$`third-party|
|2011-12-24            |具体的だが冗長的なフィルタをコメントアウトし、小数のシンプルなフィルタでカバーできるように書き換えた（Convert concrete filters into simple ones which cover more than before.）<br />● `|`http:`*`/ad-<br />● `|`https:`*`/ad-<br />● /ad-image/`*` -> ! /ad-image/`*`<br />● /ad-images/`*` -> ! /ad-images/`*`<br />● /ad-navi/ga/`*` -> ! /ad-navi/ga/`*`<br />● `|`http:`*`/ad.<br />● `|`https:`*`/ad.<br />● /ad.act? -> ! /ad.act?<br />● /ad.asp? -> ! /ad.asp?<br />● /ad.asp`|` -> ! /ad.asp`|`<br />● /ad.aspx? -> ! /ad.aspx?<br />● /ad.aspx`|` -> ! /ad.aspx`|`<br />● /ad.js -> ! /ad.js<br />● /ad.php?id= -> ! /ad.php?id=<br />● `|`http:`*`/ad/<br />● `|`https:`*`/ad/<br />● /ad/200`_` -> ! /ad/200`_`<br />● /ad/banner- -> ! /ad/banner-<br />● /ad/banner. -> ! /ad/banner.<br />● /ad/banner/`*` -> ! /ad/banner/`*`<br />● /ad/banner? -> ! /ad/banner?<br />● /ad/banner`_` -> ! /ad/banner`_`<br />● /ad/click. -> ! /ad/click.<br />● /ad/control- -> ! /ad/control-<br />● /ad/control. -> ! /ad/control.<br />● /ad/control/`*` -> ! /ad/control/`*`<br />● /ad/control? -> ! /ad/control?<br />● /ad/control`_` -> ! /ad/control`_`<br />● /ad/iframe- -> ! /ad/iframe-<br />● /ad/iframe. -> ! /ad/iframe.<br />● /ad/iframe/`*` -> ! /ad/iframe/`*`<br />● /ad/iframe? -> ! /ad/iframe?<br />● /ad/iframe`_` -> ! /ad/iframe`_`<br />● /ad/iframes- -> ! /ad/iframes-<br />● /ad/iframes. -> ! /ad/iframes.<br />● /ad/iframes/`*` -> ! /ad/iframes/`*`<br />● /ad/iframes? -> ! /ad/iframes?<br />● /ad/iframes`_` -> ! /ad/iframes`_`<br />● /ad/image- -> ! /ad/image-<br />● /ad/image. -> ! /ad/image.<br />● /ad/image/`*` -> ! /ad/image/`*`<br />● /ad/image? -> ! /ad/image?<br />● /ad/image`_` -> ! /ad/image`_`<br />● /ad/images- -> ! /ad/images-<br />● /ad/images. -> ! /ad/images.<br />● /ad/images/`*` -> ! /ad/images/`*`<br />● /ad/images? -> ! /ad/images?<br />● /ad/images`_` -> ! /ad/images`_`<br />● /ad/index- -> ! /ad/index-<br />● /ad/index. -> ! /ad/index.<br />● /ad/index/`*` -> ! /ad/index/`*`<br />● /ad/index? -> ! /ad/index?<br />● /ad/index`_` -> ! /ad/index`_`<br />● /ad/load`_`ad- -> ! /ad/load`_`ad-<br />● /ad/load`_`ad. -> ! /ad/load`_`ad.<br />● /ad/load`_`ad/`*` -> ! /ad/load`_`ad/`*`<br />● /ad/load`_`ad? -> ! /ad/load`_`ad?<br />● /ad/load`_`ad`_` -> ! /ad/load`_`ad`_`<br />● /ad/pr`_`img- -> ! /ad/pr`_`img-<br />● /ad/pr`_`img. -> ! /ad/pr`_`img.<br />● /ad/pr`_`img/`*` -> ! /ad/pr`_`img/`*`<br />● /ad/pr`_`img? -> ! /ad/pr`_`img?<br />● /ad/pr`_`img`_` -> ! /ad/pr`_`img`_`<br />● /ad/preview- -> ! /ad/preview-<br />● /ad/preview. -> ! /ad/preview.<br />● /ad/preview/`*` -> ! /ad/preview/`*`<br />● /ad/preview? -> ! /ad/preview?<br />● /ad/preview`_` -> ! /ad/preview`_`<br />● /ad/show- -> ! /ad/show-<br />● /ad/show. -> ! /ad/show.<br />● /ad/show/`*` -> ! /ad/show/`*`<br />● /ad/show? -> ! /ad/show?<br />● /ad/show`_` -> ! /ad/show`_`<br />● `|`http:`*`/ad?<br />● `|`https:`*`/ad?<br />● /ad?act= -> ! /ad?act=<br />● /ad?loc= -> ! /ad?loc=<br />● `|`http:`*`/ad`_`<br />● `|`https:`*`/ad`_`<br />● /ad`_`agency- -> ! /ad`_`agency-<br />● /ad`_`agency. -> ! /ad`_`agency.<br />● /ad`_`agency/`*` -> ! /ad`_`agency/`*`<br />● /ad`_`agency? -> ! /ad`_`agency?<br />● /ad`_`agency`_` -> ! /ad`_`agency`_`<br />● /ad`_`area- -> ! /ad`_`area-<br />● /ad`_`area. -> ! /ad`_`area.<br />● /ad`_`area/`*` -> ! /ad`_`area/`*`<br />● /ad`_`area? -> ! /ad`_`area?<br />● /ad`_`area`_` -> ! /ad`_`area`_`<br />● /ad`_`banner- -> ! /ad`_`banner-<br />● /ad`_`banner. -> ! /ad`_`banner.<br />● /ad`_`banner/`*` -> ! /ad`_`banner/`*`<br />● /ad`_`banner? -> ! /ad`_`banner?<br />● /ad`_`banner`_` -> ! /ad`_`banner`_`<br />● /ad`_`bottom- -> ! /ad`_`bottom-<br />● /ad`_`bottom. -> ! /ad`_`bottom.<br />● /ad`_`bottom/`*` -> ! /ad`_`bottom/`*`<br />● /ad`_`bottom? -> ! /ad`_`bottom?<br />● /ad`_`bottom`_` -> ! /ad`_`bottom`_`<br />● /ad`_`box- -> ! /ad`_`box-<br />● /ad`_`box. -> ! /ad`_`box.<br />● /ad`_`box/`*` -> ! /ad`_`box/`*`<br />● /ad`_`box? -> ! /ad`_`box?<br />● /ad`_`box`_` -> ! /ad`_`box`_`<br />● /ad`_`common- -> ! /ad`_`common-<br />● /ad`_`common. -> ! /ad`_`common.<br />● /ad`_`common/`*` -> ! /ad`_`common/`*`<br />● /ad`_`common? -> ! /ad`_`common?<br />● /ad`_`common`_` -> ! /ad`_`common`_`<br />● /ad`_`iframe- -> ! /ad`_`iframe-<br />● /ad`_`iframe. -> ! /ad`_`iframe.<br />● /ad`_`iframe/`*` -> ! /ad`_`iframe/`*`<br />● /ad`_`iframe? -> ! /ad`_`iframe?<br />● /ad`_`iframe`_` -> ! /ad`_`iframe`_`<br />● /ad`_`iframes- -> ! /ad`_`iframes-<br />● /ad`_`iframes. -> ! /ad`_`iframes.<br />● /ad`_`iframes/`*` -> ! /ad`_`iframes/`*`<br />● /ad`_`iframes? -> ! /ad`_`iframes?<br />● /ad`_`iframes`_` -> ! /ad`_`iframes`_`<br />● /ad`_`image- -> ! /ad`_`image-<br />● /ad`_`image. -> ! /ad`_`image.<br />● /ad`_`image/`*` -> ! /ad`_`image/`*`<br />● /ad`_`image? -> ! /ad`_`image?<br />● /ad`_`image`_` -> ! /ad`_`image`_`<br />● /ad`_`images- -> ! /ad`_`images-<br />● /ad`_`images. -> ! /ad`_`images.<br />● /ad`_`images/`*` -> ! /ad`_`images/`*`<br />● /ad`_`images? -> ! /ad`_`images?<br />● /ad`_`images`_` -> ! /ad`_`images`_`<br />● /ad`_`img- -> ! /ad`_`img-<br />● /ad`_`img. -> ! /ad`_`img.<br />● /ad`_`img/`*` -> ! /ad`_`img/`*`<br />● /ad`_`img? -> ! /ad`_`img?<br />● /ad`_`img`_` -> ! /ad`_`img`_`<br />● /ad`_`imgs- -> ! /ad`_`imgs-<br />● /ad`_`imgs. -> ! /ad`_`imgs.<br />● /ad`_`imgs/`*` -> ! /ad`_`imgs/`*`<br />● /ad`_`imgs? -> ! /ad`_`imgs?<br />● /ad`_`imgs`_` -> ! /ad`_`imgs`_`<br />● /ad`_`insight- -> ! /ad`_`insight-<br />● /ad`_`insight. -> ! /ad`_`insight.<br />● /ad`_`insight/`*` -> ! /ad`_`insight/`*`<br />● /ad`_`insight? -> ! /ad`_`insight?<br />● /ad`_`insight`_` -> ! /ad`_`insight`_`<br />● /ad`_`keyword- -> ! /ad`_`keyword-<br />● /ad`_`keyword. -> ! /ad`_`keyword.<br />● /ad`_`keyword/`*` -> ! /ad`_`keyword/`*`<br />● /ad`_`keyword? -> ! /ad`_`keyword?<br />● /ad`_`keyword`_` -> ! /ad`_`keyword`_`<br />● /ad`_`layout- -> ! /ad`_`layout-<br />● /ad`_`layout. -> ! /ad`_`layout.<br />● /ad`_`layout/`*` -> ! /ad`_`layout/`*`<br />● /ad`_`layout? -> ! /ad`_`layout?<br />● /ad`_`layout`_` -> ! /ad`_`layout`_`<br />● /ad`_`parts- -> ! /ad`_`parts-<br />● /ad`_`parts. -> ! /ad`_`parts.<br />● /ad`_`parts/`*` -> ! /ad`_`parts/`*`<br />● /ad`_`parts? -> ! /ad`_`parts?<br />● /ad`_`parts`_` -> ! /ad`_`parts`_`<br />● /ad`_`plugin- -> ! /ad`_`plugin-<br />● /ad`_`plugin. -> ! /ad`_`plugin.<br />● /ad`_`plugin/`*` -> ! /ad`_`plugin/`*`<br />● /ad`_`plugin? -> ! /ad`_`plugin?<br />● /ad`_`plugin`_` -> ! /ad`_`plugin`_`<br />● /ad`_`statistics- -> ! /ad`_`statistics-<br />● /ad`_`statistics. -> ! /ad`_`statistics.<br />● /ad`_`statistics/`*` -> ! /ad`_`statistics/`*`<br />● /ad`_`statistics? -> ! /ad`_`statistics?<br />● /ad`_`statistics`_` -> ! /ad`_`statistics`_`<br />● /ad`_`timer- -> ! /ad`_`timer-<br />● /ad`_`timer. -> ! /ad`_`timer.<br />● /ad`_`timer/`*` -> ! /ad`_`timer/`*`<br />● /ad`_`timer? -> ! /ad`_`timer?<br />● /ad`_`timer`_` -> ! /ad`_`timer`_`<br />● /ad`_`top- -> ! /ad`_`top-<br />● /ad`_`top. -> ! /ad`_`top.<br />● /ad`_`top/`*` -> ! /ad`_`top/`*`<br />● /ad`_`top? -> ! /ad`_`top?<br />● /ad`_`top`_` -> ! /ad`_`top`_`<br />● /ad`_`tpl. -> ! /ad`_`tpl.<br />● /ad`_`view- -> ! /ad`_`view-<br />● /ad`_`view. -> ! /ad`_`view.<br />● /ad`_`view/`*` -> ! /ad`_`view/`*`<br />● /ad`_`view? -> ! /ad`_`view?<br />● /ad`_`view`_` -> ! /ad`_`view`_`<br />● `|`http:`*`-ad-<br />● `|`https:`*`-ad-<br />● `|`http:`*`-ad.<br />● `|`https:`*`-ad.<br />● `|`http:`*`-ad/<br />● `|`https:`*`-ad/<br />● `|`http:`*`-ad?<br />● `|`https:`*`-ad?<br />● `|`http:`*`-ad`_`<br />● `|`https:`*`-ad`_`<br />● `|`http:`*`.ad-<br />● `|`https:`*`.ad-<br />● `|`http:`*`.ad.<br />● `|`https:`*`.ad.<br />● `|`http:`*`.ad/<br />● `|`https:`*`.ad/<br />● `|`http:`*`.ad?<br />● `|`https:`*`.ad?<br />● `|`http:`*`.ad`_`<br />● `|`https:`*`.ad`_`<br />● `|`http:`*`?ad-<br />● `|`https:`*`?ad-<br />● `|`http:`*`?ad.<br />● `|`https:`*`?ad.<br />● `|`http:`*`?ad/<br />● `|`https:`*`?ad/<br />● `|`http:`*`?ad?<br />● `|`https:`*`?ad?<br />● `|`http:`*`?ad`_`<br />● `|`https:`*`?ad`_`<br />● ?ad`_`size= -> ! ?ad`_`size=<br />● ?ad`_`type= -> ! ?ad`_`type=<br />● ?ad`_`unit= -> ! ?ad`_`unit=<br />● `|`http:`*``_`ad-<br />● `|`https:`*``_`ad-<br />● `|`http:`*``_`ad.<br />● `|`https:`*``_`ad.<br />● `|`http:`*``_`ad/<br />● `|`https:`*``_`ad/<br />● `|`http:`*``_`ad?<br />● `|`https:`*``_`ad?<br />● `|`http:`*``_`ad`_`<br />● `|`https:`*``_`ad`_`<br />● `_`ad.jsp? -> ! `_`ad.jsp?<br />● `_`ad.jsp`|` -> ! `_`ad.jsp`|`<br />● `_`ad.ptv? -> ! `_`ad.ptv?<br />● `_`ad`_`agency`_` -> ! `_`ad`_`agency`_`<br />● `_`ad`_`leaf.`$`script -> ! `_`ad`_`leaf.`$`script<br />● `_`ad`_`loader.`$`script -> ! `_`ad`_`loader.`$`script<br />● `_`ad`_`statistics- -> ! `_`ad`_`statistics-<br />● `_`ad`_`statistics. -> ! `_`ad`_`statistics.<br />● `_`ad`_`statistics/ -> ! `_`ad`_`statistics/<br />● `_`ad`_`statistics? -> ! `_`ad`_`statistics?<br />● `_`ad`_`statistics`_` -> ! `_`ad`_`statistics`_`|
|2011-12-24            |パラノイドフィルタ購読から移動。/storage.swf はサードパーティの 1x1 Flash でデータ収集用と考えられる（Modified and moved from the Paranoid subscription. /storage.swf is 1x1 Flash.）<br />● /storage.`$`object -> `|``|`cloudfront.net`^``*`/storage.`$`object|
|2011-12-23            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`711av.com`^``$`third-party|
|2011-12-23            |yahoo.com のアクセス解析をブロック（Block third-party analytics by yahoo.com.）<br />● /ystat.|
|2011-12-23            |サードパーティのデート系広告をブロック（Block third-party dating ADs.）<br />● `|``|`getiton.com`^``$`third-party|
|2011-12-23            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`tizerka.net`^``$`third-party<br />● /tizers-<br />● /tizers.<br />● /tizers/`*`<br />● /tizers?<br />● /tizers`_`|
|2011-12-23            |サードパーティの Flash を使ったトラッキングをパラノイドフィルタ購読でブロック（Block third-party tracking using Flash, with the Paranoid subscription.）<br />● /storage.`$`object|
|2011-12-23            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`cellcastmedia.com`^``$`third-party|
|2011-12-23            |広告もしくは [悪意のある iframe](http://blog.sucuri.net/2011/12/malware-getting-called-from-php-ini.html) をブロック（Block ADs or [malicious iframes](http://blog.sucuri.net/2011/12/malware-getting-called-from-php-ini.html).）<br />● .info/ad-<br />● .info/ad.<br />● .info/ad/<br />● .info/ad?<br />● .info/ad`_`|
|2011-12-22            |重複するフィルタを削除（Eliminated duplicated filters.）<br />~~● /css/ads.css~~<br />● /image/ads.<br />● /images/ads.<br />● /img/ads.<br />● /imgs/ads.|
|2011-12-22            |おすすめブロックを非表示（Hide a recommendation block.）<br />● nicovideo.jp`#``#``#`Recommend|
|2011-12-22            |重複するフィルタを削除（Eliminated duplicated filters.）<br />~~● `|``|`nicovideo.jp/res/js/ad`_`~~|
|2011-12-22            |広告をブロック（Block ADs.）<br />● /res/js/ad-<br />● /res/js/ad.<br />● /res/js/ad/`*`<br />● /res/js/ad?<br />● /res/js/ad`_`|
|2011-12-22            |検索ボックスの両側にある不要なフラッシュをブロック（Block Flash aside of search box.）<br />● `|``|`nimg.jp`^``*`/searchformflash/|
|2011-12-22            |バナー広告をブロック（Block banner ADs.）<br />● /img/watch/tag`_`sync/`*`|
|2011-12-20            |アクセス解析生成スクリプトとその生成された 1x1 画像をブロック（Block analytics generators and its 1x1 image, reported via Issue Report.）<br />● `|``|`etoyota.net/include/js/measurementBeacon.`$`script<br />● `|``|`etoyota.net/measurement/|
|2011-12-20            |パラノイドフィルタ購読でリンク生成スクリプトをブロック（Block link generator with the Paranoid subscription, reported via Issue Report.）<br />● `|``|`excite.co.jp/feed/news/js/`$`script|
|2011-12-19            |広告をブロック（Block ADs.）<br />● &adsource-<br />● &adsource.<br />● &adsource/`*`<br />● &adsource?<br />● &adsource`_`<br />● /adsource-<br />● /adsource.<br />● /adsource/`*`<br />● /adsource?<br />● /adsource`_`<br />● ?adsource-<br />● ?adsource.<br />● ?adsource/`*`<br />● ?adsource?<br />● ?adsource`_`<br />● `_`adsource-<br />● `_`adsource.<br />● `_`adsource/`*`<br />● `_`adsource?<br />● `_`adsource`_`|
|2011-12-19            |パラノイドフィルタ購読で広告をブロック（Block ADs with the Pranoid subscription.）<br />● /slot-<br />● /slot.<br />● /slot/`*`<br />● /slot?<br />● /slot`_`<br />● &slot=<br />● ?slot=|
|2011-12-19            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`adchemical.com`^``$`third-party<br />●  `|``|`lfstmedia.com`^``$`third-party|
|2011-12-19            |underdogmedia.com の [悪名高い１](http://www.mywot.com/en/scorecard/udmserve.net) [悪名高い２](http://www.siteadvisor.com/sites/udmserve.net/msgpage) サードパーティ iframe 広告をブロック（Block third-party [notorious1](http://www.mywot.com/en/scorecard/udmserve.net) [notorious2](http://www.siteadvisor.com/sites/udmserve.net/msgpage) iframe ADs produced by underdogmedia.com .）<br />● `|``|`udmserve.net`^`|
|2011-12-19            |Google Analytics 生成スクリプトをブロック（Block a Google Analytics generator.）<br />● /makePCookie`_`|
|2011-12-19            |iframe 広告をブロック（Block iframe ADs.）<br />● `_`ad.ptv?|
|2011-12-19            |広告を非表示（Hide ADs.）<br />● `#``#``#`ad`_`frame<br />● `#``#``#`adContainer<br />● `#``#``#`adFrame|
|2011-12-19            |バナー広告をブロック（Block banner ADs.）<br />● `_`adv`_`img/<br />● `_`adv`_`imgs/|
|2011-12-19            |静的なランキングのリンクを非表示（Hide static ranking links.）<br />● `#``#`a[href`*`=".blogmura.com/in/"]|
|2011-12-17            |パラノイドフィルタ購読で Live Mail の左サイドにあるフォルダに反応しない不具合をホワイトリスト追加で回避（Added whitelist to avoid false positives at mail.live.com when you click folders in the left column, with the Paranoid subscription, reported via Issue Report.）<br />● `@``@``|``|`wlxrs.com`^``*`Popover.`$`script|
|2011-12-17            |パラノイドフィルタ購読でフィルタのバリエーション追加（Added some filters to be more versatile in the Paranoid subscription.）<br />● /popup-`$`script<br />● /popup/`*``$`script<br />● /popup?`$`script<br />● /popup`_``$`script|
|2011-12-17            |サードパーティのビデオ用アクセス解析をブロック（Block third-party video analytics.）<br />● `|``|`telemetryverification.net`^``$`third-party|
|2011-12-17            |ポップアップのランディングページとその発生元ドメインをブロック（Block popup landing pages and its source domain.）<br />● `|``|`sarenza.com`^``$`popup<br />● `|`http:`$`popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`veoh.com`|`yourlib.net -> `|`http:`$`popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`un-lien.fr`|`veoh.com`|`yourlib.net|
|2011-12-17            |Adblock Plus の最低動作バージョンを 2.0 に変更（Updated ABP minimum version requirement to 2.0）<br />● `[`Adblock Plus 1.3.10`]` -> `[`Adblock Plus 2.0`]`|
|2011-12-16            |Slow Downlad バナークリック後、JavaScript で CAPTCHA 表示に切り替わらない不具合を避けるためコメントアウト（Commented out to avoid a false positive which block banner change showing CAPTCHA. JavaScript is required. Originally reported via Issue Report. Advised by @seatside）<br />● `|``|`fileserve.com/script/bannerTimer.`$`script -> ! `|``|`fileserve.com/script/bannerTimer.`$`script|
|2011-12-16            |微調整（Minor adjustment.）<br />● d.hatena.ne.jp`#``#``#`odai-container -> hatena.ne.jp`#``#``#`odai-container<br />● d.hatena.ne.jp`#``#`.notice-container|
|2011-12-16            |先日の twitch.tv 同様の問題を抱える justin.tv をホワイトリストの適用ドメインに追加（Added justin.tv to avoid a false positive, repoted via Issue Report.）<br />● @@`|``|`vox-static.liverail.com/swf/`*`/admanager.$domain=twitch.tv -> @@`|``|`vox-static.liverail.com/swf/`*`/admanager.$domain=justin.tv`|`twitch.tv|
|2011-12-16            |Google 系の広告を非表示（Hide ADs.）<br />● ##`*`[id`^`="google`_`ad"]:not(body):not(input)|
|2011-12-15            |ブロック後のショッピングページが焼け野原のように酷いので、ある程度見えるようにホワイトリストで調整（Loosen promotion image blockings on a yahoo shopping site because it looked too ugly....）<br />● @@/promotion/`*`$domain=shopping.yahoo.co.jp|
|2011-12-15            |ポップアップのソースドメインを追加（Added a popup source domain.）<br />● `|`http:$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`veoh.com -> `|`http:$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`veoh.com`|`yourlib.net|
|2011-12-15            |[悪名高い](http://www.mywot.com/en/scorecard/blogabouthis.com)サードパーティのポップアップランディングページをブロック（Block a [notorious](http://www.mywot.com/en/scorecard/blogabouthis.com) third-party popup landing page.）<br />● `|``|`blogabouthis.com`^`$popup|
|2011-12-15            |広告をブロック（Block ADs.）<br />● /aan/`*`/ad/`*`<br />● /ad/`*`&slot=|
|2011-12-15            |ポップオーバー広告をパラノイドフィルタ購読でブロック（Block popover AD scripts with the Pranoid subscription.）<br />● /popover-$script<br />● /popover.$script<br />● /popover/`*`$script<br />● /popover?$script<br />● /popover`_`$script|
|2011-12-14            |0x0 画像とクッキーを使ったトラッキング生成スクリプトをブロック（Block 0x0 image tracker with cookies.）<br />● -amazon.com`^``*`/msa/|
|2011-12-14            |バナー広告をブロック（Block banner ADs.）<br />● `_`amazontcg`_`|
|2011-12-14            |静的な area タグを使ったアフィリエイト広告を非表示（Hide static area links with amazon affiliates.）<br />● amazon.co.jp,amazon.com##area[href`*`="%3Ftag%3D"][href`*`="-22%26"]|
|2011-12-14            |読み込み中の gif 画像がいつまでも表示される問題を回避（Added to the whitelist to avoid never-ending loading gif.）<br />● @@/history/external/`*`$domain=amazon.co.jp`|`amazon.com|
|2011-12-14            |アフィリエイトタグ付きリンクを非表示（Hide Amazon links with affiliate tags.）<br />● ##a[href`*`="amazon."][href`*`="/gp/"][href`*`="?tag="][href`*`="-22&"]<br />● ##a[href`*`="amazon."][href`*`="%3Ftag%3D"][href`*`="-22%26"]|
|2011-12-14            |パラノイドフィルタ購読の条件を緩和（Adjusted the Paranoid subscription to be more versatile.）<br />● ##a[href`*`="amazon."][href`*`="/gp/product/"][href`*`="&tag="][href`*`="-22&"] -> ##a[href`*`="amazon."][href`*`="/gp/"][href`*`="&tag="][href`*`="-22&"]|
|2011-12-14            |~~迷惑なポップオーバーをブロック（Hide annoying popovers.）~~商品拡大表示でした…orz Dec 15, 2011 修正<br />~~● amazon.co.jp,amazon.com###ap`_`container~~|
|2011-12-14            |iframe 広告とその iframe 自体をブロック（Block an iframe AD generator and generated iframes.）<br />● -amazon.com`^``*`/browser-scripts/DA-<br />● -amazon.com`^``*`/browser-scripts/DAE-<br />● /aan/`*`/amazon/`*`<br />● `|``|`amazon.co.jp/aan/<br />● `|``|`amazon.com/aan/<br />● amazon.co.jp,amazon.com##`*`[id`^`="DA"]|
|2011-12-14            |おすすめ商品をブロック及び非表示（Block and hide recommending products with the Paranoid subscription.）<br />● -amazon.com`^``*`-campaigns/<br />● amazon.co.jp,amazon.com##.rcm<br />● amazon.co.jp,amazon.com##.rcmBody|
|2011-12-14            |外部へのロギングをブロック（Block sending requests to external loggers.）<br />● /external/`*`$domain=amazon.co.jp`|`amazon.com|
|2011-12-14            |静的なバナー広告をブロック（Hide static bannner ADs.）<br />● amazon.co.jp###cbcc`_`banner`_`container|
|2011-12-13            |パラノイドフィルタ購読で強制リロードスクリプトをブロック（Block annoying forced reloading scripts found mostly on economic news providers, with the Paranoid subscription.）<br />● /refresh.$script|
|2011-12-13            |ロイターの通貨レート表示部分の国旗がブロックされる不具合に対応（Added option to avoid false positives with flag images, reported via Issue Report.）<br />● `|``|`s2.reutersmedia.net`^` -> `|``|`s2.reutersmedia.net`^`$script|
|2011-12-13            |trustclick.ne.jp や ladmp.com に通じる 1x1 画像トラッキング生成スクリプトをブロック（Block third-party 1x1 image tracking generators leading to trustclick.ne.jp and ladmp.com .）<br />● `|``|`beanscattering.jp`^`|
|2011-12-13            |1x1 画像を使ったサードパーティのトラッキングをブロック（Block third-party trackings using 1x1 images.）<br />● `|``|`ladmp.com`^`|
|2011-12-13            |reuters.com から reutersmedia.net へのドメイン変更に対応（Fixed for changed a server domain from reuters.com to reutersmedia.net .）<br />● `|``|`reuters.com/resources/js/adFrequencyCapping. -> /adFrequencyCapping.<br />● `|``|`reuters.com/resources/js/dart. -> /dart.<br />● `|``|`reuters.com/resources/js/introMessageRedirect. -> /introMessageRedirect.|
|2011-12-13            |迷惑な場所にある「お題」ブロックを非表示（Hide annoying ODAI block in edit screen.）<br />● d.hatena.ne.jp###odai-container|
|2011-12-12            |Flash 広告等をブロック（Block ADs like Flash.）<br />● /promoPlayer.|
|2011-12-12            |imgchili.com をポップアップ広告の発生源ドメインに追加（Added imgchili.com as a popup source domain.）<br />● `|`http:$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`veoh.com -> `|`http:$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`imgchili.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`veoh.com|
|2011-12-12            |ポップアップ広告のランディングページをブロック（Block annoying popup landing pages.）<br />● `|``|`enterfactory.com`^`$popup|
|2011-12-11            |微調整（Minor adjustment.）<br />● @@`|``|`liverail.com/crossdomain.xml -> @@`|``|`liverail.com/crossdomain.xml`|`<br />● @@`|``|`tubemogul.com/crossdomain.xml -> @@`|``|`tubemogul.com/crossdomain.xml`|`<br />● @@`|``|`conviva.com/crossdomain.xml -> @@`|``|`conviva.com/crossdomain.xml`|`|
|2011-12-11            |不具合レポートの的確な指摘・解決策の提案により twitch.tv での不具合をホワイトリスト追加で回避（Thanks to a user via Issue Report, added the following whitelist to avoid a false positive at twitch.tv .）<br />● @@`|``|`vox-static.liverail.com/swf/`*`/admanager.$domain=twitch.tv|
|2011-12-10            |視聴中チャンネル用 iframe をパラノイドフィルタ購読でブロック（Hide channel ADs with the Paranoid subscription.）<br />● ustream.tv###PartnerFrameSide<br />● ustream.tv###PartnerFrameTop|
|2011-12-10            |ustream.tv で昨日とは別の新たな Flash がクラッシュする不具合を発見し修正（Fixed another new false positive found at ustream.tv today.）<br />● @@`|``|`livepassdl.conviva.com`^``*`/LivePassModuleMain.$object-subrequest|
|2011-12-09            |広告をブロック（Block ADs.）<br />● /getAdv-<br />● /getAdv.<br />● /getAdv/`*`<br />● /getAdv?<br />● /getAdv`_`<br />● /getAdvert-<br />● /getAdvert.<br />● /getAdvert/`*`<br />● /getAdvert?<br />● /getAdvert`_`<br />● /getAdvertisement-<br />● /getAdvertisement.<br />● /getAdvertisement/`*`<br />● /getAdvertisement?<br />● /getAdvertisement`_`<br />● /getAdverts-<br />● /getAdverts.<br />● /getAdverts/`*`<br />● /getAdverts?<br />● /getAdverts`_`|
|2011-12-09            |ustream.tv で conviva フィルタの新たな不具合。かつて www.youtube.com/oracle で発生した不具合と同じ模様。その後不要でコメントアウトしていたホワイトリストを復活させ対応（New false positives with conviva filters found at ustream.tv though the same problem happened before at www.youtube.com/oracle, which brought the past commented out filters back into life.）<br />● ! @@`|``|`conviva.com/crossdomain.xml -> @@`|``|`conviva.com/crossdomain.xml<br />● ! @@`|``|`conviva.com/lpconfig/cfg/ -> @@`|``|`conviva.com/lpconfig/cfg/|
|2011-12-09            |広告をブロック（Block ADs.）<br />● /appad-<br />● /appad.<br />● /appad/`*`<br />● /appad?<br />● /appad`_`<br />● /appads-<br />● /appads.<br />● /appads/`*`<br />● /appads?<br />● /appads`_`|
|2011-12-09            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`freenew.net/res/img/app-logo/|
|2011-12-08            |広告リンクを非表示（Hide AD links, reported via Issue Report.）<br />● ##a[href`*`="/clicker."][href`*`="/redirect."]|
|2011-12-07            |ドメイン例外からホワイトリストに移行（Moved from domain exception into the whitelist.）<br />● @@`|``|`google.com/adsense/$document<br />● @@`|``|`gstatic.com/analytics/ -> @@`|``|`google.com/analytics/$document<br />● @@`|``|`accounts.google.com/ServiceLogin?service=$document|
|2011-12-07            |ドメイン制限からホワイトリストに移行するため一旦オプションを削除。これにより Adsense 管理画面等で不具合が発生すると予想されます。その際は Adblock Plus アイコンを右クリックして「このページの不具合を報告」願います（Removed domain restriction to prepare its move to the whitelist.）<br />● .adsense-$domain=~google.com -> .adsense-<br />● /adsense-$domain=~google.com -> /adsense-<br />● /adsense.$domain=~google.com -> /adsense.<br />● /adsense/`*`$domain=~google.com -> /adsense/`*`<br />● /adsense`_`$domain=~google.com -> /adsense`_`|
|2011-12-07            |enatural.co.jp のサードパーティ 0x0 リファラー付き画像をブロック（Block third-party 0x0 images and its generators used for referrer analytics produced by enatural.co.jp, reported via Issue Report.）<br />● /logwrite.$image<br />● `|``|`12no3.com`^`<br />● `|``|`22no3.com`^`|
|2011-12-07            |パラノイドフィルタ購読で iGoogle のガジェットが表示されない問題をホワイトリストで回避（Added whitelist in the Paranoid subscription to avoid false positives reported via Issue Report.）<br />● @@`|``|`www.google.`*`/igoogle-module?`*`&exp`_`track`_`js=<br />● @@`|``|`ig.gmodules.com/gadgets/`*`&exp`_`track`_`js=$domain=www.google.co.jp`|`www.google.com|
|2011-12-06            |静的な doubleclick テキスト広告を含む iframe をブロック（Block AD iframes displaying static doubleclick text AD links, reported via Issue Report.）<br />● `|``|`bwp.zdnet.com`^`|
|2011-12-06            |静的な広告リンクを非表示（Hide static AD links.）<br />● ##a[href`*`=".doubleclick.net/aclk?"]|
|2011-12-06            |twitter.com 検索結果に不要な「人気の画像」と「人気のビデオ」のサイドカラム表示をブロック（Block unwanted popular images and videos in the side column on the search result pages, with the Paranoid subscription.）<br />● `|``|`api.twitter.com`^``*`search/`*``_`facets.|
|2011-12-05            |不具合を避けるため修正（Fixed to avoid false positives.）<br />● @@`|``|`reports.adblockplus.org`^`$elemhide -> @@`|``|`adblockplus.org`^`$elemhide|
|2011-12-05            |ポップアップのランディングページをブロック（Block popup landing pages.）<br />● `|``|`hunt4tunes.com`^`$popup|
|2011-12-05            |別名ドメイン a-static.com に通じる [悪名高い１](http://www.mywot.com/en/scorecard/adserver.adreactor.com) [悪名高い２](http://www.siteadvisor.com/sites/adreactor.com/msgpage) サードパーティ Flash iframe 画像バナー広告生成スクリプトをブロック（Block [notorious1](http://www.mywot.com/en/scorecard/adserver.adreactor.com) [notorious2](http://www.siteadvisor.com/sites/adreactor.com/msgpage) third-party Flash, iframe and image banner AD generators leading to its alias domain a-static.com .）<br />● `|``|`adreactor.com`^`$third-party|
|2011-12-05            |iframe バナー広告をブロック（Block iframe banner ADs.）<br />● /campaign?cid=<br />● /media?mid=<br />● /zone?zid=|
|2011-12-05            |Google の広告をブロック（Block google ADs.）<br />● /uds/api/ads/`*`|
|2011-12-05            |ドメイン制限からホワイトリストに移行するため、一旦オプションを削除。これにより iGoogle ガジェットに不具合が発生するかもしれないので、その際は Adblock Plus アイコンを右クリックして「このページの不具合を報告」願います（Removed domain restriction in the Paranoid subscription to prepare its move to the whitelist.）<br />● `_`track`_`$domain=~gmodules.com`|`~google.com`|`~google.co.jp -> `_`track`_`<br />● `_`tracker.$domain=~google.com`|`~google.co.jp -> `_`tracker.|
|2011-12-05            |サードパーティの iframe バナー広告をブロック。a-static.com は多分 adreactor.com の別名ドメイン（Block third-party iframe banner ADs. Probably a-static.com is an alias of adreactor.com .）<br />● `|``|`a-static.com`^`|
|2011-12-05            |jasmin.hu の livejasmin.com でパラメータ付き 1x1 画像を使ったトラッキングで使われている ip あどれすをブロック（Block an ip of livejasmin.com produced by jasmin.hu, using third-party 1x1 image trackings with parameters .）<br />● `|``|`80.77.113.200`^`|
|2011-12-04            |iframe を使ったサードパーティのトラッキングをブロック（Block third-party tag trackings using iframes.）<br />● `|``|`adsupply.com`^`$third-party|
|2011-12-04            |flyingcroc.net のサードパーティ広告をブロック（Block third-party ADs produced by flyingcroc.net .）<br />● `|``|`sexad.net`^`|
|2011-12-04            |linkbucks.com の別名ドメインをブロック（Block the alias domain of linkbucks.com .）<br />● `|``|`linkbucksmedia.com`^`$third-party|
|2011-12-04            |ポップアップ広告ランディングページをブロック（Block popup AD landing pages.）<br />● `|``|`picbucks.com`^`$popup|
|2011-12-04            |Flash カウンターをブロック。理由は https://code.google.com/p/adblock-plus-japanese-filter/wiki/FAQ FAQ] 『カウンターが表示されないのはなぜ？』参照（Block a Flash counter.）<br />● `|``|`99widgets.com/counters/|
|2011-12-04            |pop6.com にも通じるサードパーティの Flash 広告生成スクリプトと iframe 広告ブロック（Block third-party Flash AD generators leading to pop6.com and iframe ADs:`|``|`passion.com`^`$third-party|
|2011-12-04            |バナー広告を非表示（Hide banner ADs.）<br />● ###top`_`banner`_`area|
|2011-12-03            |邪魔なオーバーレイ広告を非表示（Hide annoying overlay ADs.）<br />● fileserve.com###bonus`_`promo<br />● fileserve.com###dialog`_`overlay|
|2011-12-03            |広告ブロックで残った空白を非表示（Hide a useless blank.）<br />● nifty.com###gifAD|
|2011-12-03            |1x1 画像を含むサードパーティのアクセス解析をブロック（Block third-party analytics including 1x1 images.）<br />● `|``|`unica.com`^`$third-party|
|2011-12-02            |パラノイドフィルタ購読でスライド動作が目障りな「オススメ」を非表示（Hide annoying dynamic sliding recommendations with the Paranoid subscription.）<br />● ustream.tv###RecommendedLive|
|2011-12-01            |charger440.jp が画像 URL にやたらと /promotion/ を入れる為に発生する不具合にホワイトリスト追加で対応（Added to the whitelist to avoid false positives. charger440.jp uses images from URLs including /promotion/`*` even though it is NOT promoting images.）<br />● @@`|``|`yimg.jp/images/promotion/charger/$domain=charger440.jp|
|2011-12-01            |広告をブロック（Block ADs.）<br />● `_`ad.jsp?<br />● `_`ad.jsp`|`|
|2011-11-30            |dailymotion.com での不具合のためコメントアウト（Commented out to avoid false positives at dailymotion.com .）<br />● `|``|`dmcdn.net/flash/dmplayer`*`/plugins/ -> ! `|``|`dmcdn.net/flash/dmplayer`*`/plugins/|
|2011-11-30            |パラノイドフィルタ購読でプライバシー情報を含むリクエストをストップ（Stop requests passing private info with the Paranoid subscription .）<br />● =male&<br />● =female&|
|2011-11-30            |静的な広告リンクを非表示（Hide static AD links.）<br />● ##a[href`*`=".r.msn.com/?ld="]|
|2011-11-30            |検索結果上部・下部・右サイドに表示される静的な広告ブロックを非表示（Hide static AD block over, under and right side of search results, reported via Issue Report .）<br />● surfcanyon.com###eastAds<br />● surfcanyon.com##.splink|
|2011-11-30            |バナー用設定ファイル？らしきものをブロック（Block banner config files?.）<br />● `|``|`livedoor.com/xml/banner.|
|2011-11-30            |livedoor.com へも対応できるよう汎用化した（Adjusted to be more versatile, reported via Issue Report.）<br />● `|``|`livedoor.jp/js/lcslog.$script -> /lcslog.$script<br />● `|``|`livedoor.jp/js/load`_`lcs.$script -> /load`_`lcs.$script|
|2011-11-30            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`5068.com`^`$third-party|
|2011-11-30            |パラノイドフィルタ購読でプライバシー情報を含むリクエストを止める（Stop requests passing private info with the Paranoid subscription.）<br />● &sex=<br />● &age=|
|2011-11-30            |iframe 広告とその関連スクリプトをブロック（Block iframe ADs and its ralated script.）<br />● `|``|`netanswerplus.saisoncard.co.jp`^``*`/phonnin.<br />● `|``|`netanswerplus.saisoncard.co.jp`^``*`/jquery.shuffle.$script|
|2011-11-30            |Yahoo! リスティング iframe 広告とスクリプトをブロック（Block Yahoo listing iframe ADs and scripts.）<br />● `|``|`a-q-f.com/openpc/yim.<br />● /yim.$script,subdocument|
|2011-11-30            |迷惑なスプラッシュオーバーレイ広告をブロック（Block annoying splashing overlay ADs.）<br />● `|``|`netanswerplus.saisoncard.co.jp`^``*`/top.$script<br />● netanswerplus.saisoncard.co.jp###fade-box|
|2011-11-30            |Google Custom Search 検索結果上部の広告ブロックを非表示（Hide AD blocks at the top of Google Custom Search results.）<br />● ##.gsc-adBlock|
|2011-11-29            |VirusTotal 統計ページの不具合をホワイトリストに追加することで回避（Added whitelist to avoid false positives with the Paranoid subscription at VirusTotal statistics pages.）<br />● @@`|``|`virustotal.com/stats/<br />● @@`|``|`virustotal.hispasecsistemas.netdna-cdn.com/js/stats-$script|
|2011-11-28            |adjuggler.com によるポップアップ広告ランディングページをブロック（Block popup AD landing pages produced by adjuggler.com, reported via Issue Report.）<br />● `|``|`adjuggler.net`^`$popup|
|2011-11-28            |微調整（Minor adjustment.）<br />● /sfga.js -> /sfga.$script|
|2011-11-27            |不具合を避けるため、ホワイトリストに追加（Added whitelist to avoid false positives reported via Issue Report.）<br />● @@`|``|`steampowered.com/public/css/promo/$stylesheet|
|2011-11-27            |ポップアップ生成スクリプトと 0x0 iframe をブロック（Block popup generators and 0x0 iframes.）<br />● `|``|`js-kit.com`^`|
|2011-11-27            |広告をブロック（Block ADs.）<br />● `|``|`iad.|
|2011-11-27            |サードパーティのポップアンダー生成スクリプトとそのランディングページをブロック（Block third-party popunder generators and its landing pages.）<br />● `|``|`popadscdn.net`^`<br />● `|``|`popads.net`^`$popup|
|2011-11-27            |パラメータ付き不可視 iframe とその中に含まれる 1x1 画像をブロック（Block invisible iframes with parameters including 1x1 images.）<br />● `|``|`ad.nttnavi.co.jp`^`|
|2011-11-27            |my-affiliate.com に通じるサードパーティ Flash アフィリエイト広告をブロック（Block third-party affiliate Flash ADs leading to my-affiliate.com .）<br />● `|``|`gekimedia.net`^`|
|2011-11-27            |不具合を避けるため、ホワイトリストに追加（Added whitelist to avoid false positives.）<br />● @@`|``|`mozilla.com`^`$elemhide<br />● @@`|``|`mozilla.com/media/img/promo.|
|2011-11-27            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`i-nature.net`^`$third-party|
|2011-11-27            |comscore.com 提供のトラッキングをブロック（Block variants of trackings by comscore.com .）<br />● -comscore-<br />● -comscore.<br />● -comscore/<br />● -comscore?<br />● -comscore`_`|
|2011-11-26            |リンク生成スクリプトをブロック（Block third-party link generators.）<br />● `|``|`rss.tc`^`$third-party|
|2011-11-26            |パラノイドフィルタ購読で geolocation 系コンテンツを非表示（Hide geolocation box contents with the Paranoid subscription, reported via Issue Report.）<br />● www.yahoo.co.jp###local|
|2011-11-25            |サードパーティのリンク生成スクリプトをブロック（Block third-party link generators.）<br />● `|``|`gravure-dvd.net`^`|
|2011-11-25            |新ウィンドウをポップアップさせるスクリプトをブロック（Block third-party popup scripts.）<br />● /run.php?user=$third-party|
|2011-11-25            |新ウィンドウをポップアップさせるスクリプトを含むドメイン（Added a popup generating domain.）<br />● `|`http:$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`veoh.com -> `|`http:$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`freshremix.ru`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`veoh.com|
|2011-11-25            |ポップアップウィンドウのランディングページをブロック（Block popup landing pages.）<br />● `|``|`searchpeack.com`^`$popup|
|2011-11-25            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`edomz.com`^`$third-party|
|2011-11-25            |パラノイドフィルタでサードパーティで迷惑なほど多過ぎるのコメント管理スクリプトをブロック（Block too many third-party annoying scripts used to manage user comments with the Paranoid subscription.）<br />● `|``|`disqus.com`^`$third-party|
|2011-11-25            |広告をブロック（Block ADs.）<br />● -textad.<br />● /overtureAd.|
|2011-11-25            |広告スクリプトとその CSS、加えて５分毎にリロードするスクリプトをブロック（Block AD scripts, its css and annoying reloading scripts.）<br />● `|``|`s2.reutersmedia.net`^`|
|2011-11-25            |DoubleClick の DART="Dynamic Advertising Reporting & Targeting" スクリプトをブロック（Block DoubleClick DART="Dynamic Advertising Reporting & Targeting" scripts.）<br />● /dart.$script|
|2011-11-24            |giveawayoftheday.com で使われているサードパーティの [悪名高い１](http://www.mywot.com/en/scorecard/informer.com) [悪名高い２](http://www.siteadvisor.com/sites/informer.com/msgpage) 詐欺関連ドメインをブロック（Block a third-party [notorious1](http://www.mywot.com/en/scorecard/informer.com) [notorious2](http://www.siteadvisor.com/sites/informer.com/msgpage) fraud domain found at giveawayoftheday.com .）<br />● `|``|`informer.com`^`$third-party|
|2011-11-24            |Adblock Plus [1.3.11a.3230](https://adblockplus.org/devbuilds/adblockplus/adblockplus-1.3.11a.3230.changelog.xhtml) から登場した"Contribute to Adblock Plus"ボタン（以前は"Recommend on Facebook"）をパラノイドフィルタ購読で非表示（Hide Replaced "Contribute" button instead of "Recommend on Facebook" implemented with Adblock Plus [1.3.11a.3230](https://adblockplus.org/devbuilds/adblockplus/adblockplus-1.3.11a.3230.changelog.xhtml), with the Paranoid subscription.）<br />● browser,navigator,messenger,songbird,midbrowser,emusic,webrunner##.abp-contributebutton|
|2011-11-23            |汎用性を高める微調整（Adjusted to be more versatile.）<br />● /kanasoku/at`_`side. -> /kanasoku`*`/at`_`side.|
|2011-11-23            |サードパーティのポップアップ発生スクリプトとその内部で定義されている 404 Not Found を返すリクエストをブロック（Block third-party popup scripts and requests returning 404 Not Found defined inside the script.）<br />● `|``|`cdn-image.com`^`<br />● `|``|`bmnq.com`^`|
|2011-11-23            |サードパーティの iframe バナー広告をブロック（Block third-party iframe banner ADs.）<br />● `|``|`domainadvertising.com`^`$third-party|
|2011-11-23            |サードパーティの 1x1 パラメータ付き画像と Cookie を使ったトラッキングをブロック（Block third-party tracking 1x1 images with cookies and parameters.）<br />● `|``|`tidaltv.com`^`$third-party|
|2011-11-23            |微調整。w55c.net は 1x1 パラメータ付き画像と Cookie を使ったトラッキング（Minor adjustment. Note that w55c.net is used for 1x1 iamge tracking with cookie and parameters in the URL, produced by dataxu.com.）<br />● `|``|`w55c.net -> `|``|`w55c.net`^`$third-party|
|2011-11-23            |ポップアップ広告のランディングページをブロック（Block a popup AD landing page.）<br />● `|``|`searchdiscovered.com`^`$popup|
|2011-11-23            |サードパーティの 0x0 iframe とその内部の不可視 iframe をブロック。それぞれ別ドメインだが同一 IP（Block third-party 0x0 iframes and its nested invisible iframes. They are hosted on the same ip.）<br />● `|``|`targetedtopic.com`^`$third-party<br />● `|``|`targetedinfo.com`^`$third-party|
|2011-11-23            |より汎用になるように微調整（Minor adjustment to be more versatile.）<br />● ##a[href`*`="amazon."][href`*`="/exec/obidos/ASIN/"][href`*`="-22/"] -> ##a[href`*`="amazon."][href`*`="/exec/obidos/ASIN/"][href`*`="-22"]|
|2011-11-23            |より汎用なフィルタに修正（Modified to be more versatile.）<br />● ##a[href`*`="//bii.xii.jp/"] -> ##a[href`*`="ii.xii.jp"]|
|2011-11-23            |より汎用なフィルタに変更して将来的な不具合を予防（Modified to be a more versatile filter.）<br />● @@`|``|`ustream.vo.llnwd.net`^``*`.flv?tracking= -> @@`|``|`llnwd.net`^``*`.flv?tracking=|
|2011-11-23            |最近 ustream.tv/recorded/ で稀に発生するようになったパラノイドフィルタ購読 ?tracking=$third-party の誤作動をホワイトリストに追加することで回避（Added whitelist to avoid rare false positives at ustream.tv/recorded/ with ?tracking=$third-party filter in the Paranoid subscription.）<br />● @@`|``|`ustream.vo.llnwd.net`^``*`.flv?tracking=|
|2011-11-22            |bitly.com で CSS をブロックしてレイアウトが崩れる問題をホワイトリストに追加することで回避（Added whitelist to avoid false positives at bitly.com reported via Issue Report.）<br />● @@`|``|`bitly.com`^``*`/css/metrics`_`|
|2011-11-22            |広告を非表示（Hide ADs.）<br />● seiga.nicovideo.jp##a[href`*`="//rd.nicovideo.jp/cc/seiga`_`top/"]|
|2011-11-21            |広告をブロック（Block ADs.）<br />● &adslot=<br />● ?adslot=|
|2011-11-21            |広告を非表示（Hide ADs.）<br />● ##.adslot<br />● ##.adSlot|
|2011-11-21            |ドメイン例外を追加して cnepub.com での不具合を回避（Added domain exception to avoid false positives at cnepub.com, reported via Issue Report.）<br />● ~itoyokado.co.jp##`*`[class$="`_`ad"]:not(.gs`_`ad):not(body):not(input) -> ~cnepub.com,~itoyokado.co.jp##`*`[class$="`_`ad"]:not(.gs`_`ad):not(body):not(input)|
|2011-11-21            |否定条件を追加して news.cnet.com での不具合を回避（Added a negative condition to avoid false positives at news.cnet.com reported via Issue Report.）<br />● ##`*`[id`^`="ads`_`"]:not(body):not(input) -> ##`*`[id`^`="ads`_`"]:not(#ads`_`backsplashSkin):not(body):not(input)|
|2011-11-21            |own3d.tv 不具合を避けるためホワイトリストに追加（Added to the whitelist to avoid false positives at own3d.tv reported via Issue Report.）<br />● @@`|``|`liverail.com/crossdomain.xml<br />● @@`|``|`liverail.com`^``*`plugins/flowplayer/<br />● @@`|``|`tubemogul.com/crossdomain.xml<br />● @@`|``|`tubemogul.com/bootloader/TubeMogulFlowPlayer.|
|2011-11-21            |アクセス解析またはトラッキングをブロック（Block analytics or tracking.）<br />● ?metric=|
|2011-11-21            |広告をブロック（Block ADs.）<br />● `|``|`ad1.<br />● `|``|`ad4.<br />● `|``|`ad5.<br />● `|``|`ad6.<br />● `|``|`ad7.<br />● `|``|`ad8.<br />● `|``|`ad9.<br />● /admanager.|
|2011-11-21            |サードパーティのビデオ用広告をブロック（Block third-party ADs for videos.）<br />● `|``|`spotxchange.com`^`$third-party|
|2011-11-21            |[悪名高い1](http://www.siteadvisor.com/sites/iforex.com/msgpage) [悪名高い2](http://www.mywot.com/en/scorecard/iforex.com) ドメインからのサードパーティ広告をブロック（Block third-party ADs from [suspicious1](http://www.siteadvisor.com/sites/iforex.com/msgpage) [suspicious2](http://www.mywot.com/en/scorecard/iforex.com) domain.）<br />● `|``|`iforex.com`^`$third-party|
|2011-11-21            |Microsoft のサードパーティ広告をブロック（Block third-party ADs by Microsoft.）<br />● `|``|`msads.net`^`|
|2011-11-21            |1x1 画像とクッキーを使ったトラッキングをブロック（Block a 1x1 image tracking with cookie.）<br />● `|``|`mynavi.jp`^``*`images/stat.|
|2011-11-20            |サードパーティ kruxdigital.com の geoip、0x0 iframe、1x1 画像やクッキーを使ったトラッキング生成スクリプトをブロック。利用する別ドメイン nexac.com も [悪名高い１](http://www.mywot.com/en/scorecard/nexac.com) [悪名高い２](http://www.siteadvisor.com/sites/nexac.com/msgpage)（Block third-party tracking generators using geoip, 0x0 iframes, 1x1 images, and cookies produced by kruxdigital.com . nexac.com is too [notorious1](http://www.mywot.com/en/scorecard/nexac.com) [notorious2](http://www.siteadvisor.com/sites/nexac.com/msgpage).）<br />● `|``|`krxd.<br />● `|``|`krxd.net`^`<br />● `|``|`nexac.com`^`|
|2011-11-20            |否定条件を追加して grooveshark.com の不具合を回避（Added negative condition to avoid false positives at grooveshark.com .）<br />● ~itoyokado.co.jp##`*`[class$="`_`ad"]:not(body):not(input) -> ~itoyokado.co.jp##`*`[class$="`_`ad"]:not(.gs`_`ad):not(body):not(input)|
|2011-11-20            |バナー広告スクリプトをブロック（Block banner AD scripts.）<br />● /banner.$script<br />● /bnr.$script|
|2011-11-20            |サードパーティのポップアップ広告ランディングページをブロック（Block third-party popup AD landing pages.）<br />● `|``|`com-net.info`^`$popup|
|2011-11-20            |1x1 画像を使ったトラッキングをブロック（Block trackings including 1x1 images.）<br />● /udctrack.<br />● `|``|`msn.com/br/chan/<br />● `|``|`udc.msn.com`^`|
|2011-11-20            |msn.com の代わりに s-msn.com を使うケースに対応（Block trackings from another domain instead of msn.com .）<br />● `|``|`s-msn.com/br/`*`/navigation.$script<br />● `|``|`s-msn.com/br/`*`/report.$script|
|2011-11-20            |汎用化した（Converted to a generic filter.）<br />● `|``|`msn.com/br/`*`/null.$image -> /null.$image|
|2011-11-20            |live.nicovideo.jp の各ページでメニューの反応がなくなる問題の原因フィルタをコメントアウト（Commented out in the Paranoid subscription to avoid false positive at live.nicovideo.jp , Menu on the right top does not respond.）<br />● `|``|`simg.jp/public/inc/watch`_`cb.$script -> ! `|``|`simg.jp/public/inc/watch`_`cb.$script|
|2011-11-19            |ポップアップ広告のランディングページをブロック（Block popup AD landing pages.）<br />● `|``|`mokkori-drive.net`^`$popup|
|2011-11-19            |スポンサー広告をブロック（Block sponsored ADs.）<br />● -sponsored-<br />● -sponsored.<br />● -sponsored/<br />● -sponsored?<br />● -sponsored`_`<br />● .sponsored-<br />● .sponsored.<br />● .sponsored/<br />● .sponsored?<br />● .sponsored`_`<br />● /sponsored-<br />● /sponsored.<br />● /sponsored/`*`<br />● /sponsored?<br />● /sponsored`_`<br />● `_`sponsored-<br />● `_`sponsored.<br />● `_`sponsored/<br />● `_`sponsored?<br />● `_`sponsored`_`|
|2011-11-19            |関係する商品広告ボックスを非表示（Hide related product AD boxes.）<br />● hatena.ne.jp###asin-rel-item|
|2011-11-19            |サードパーティの静的なスパム誘導広告リンクを非表示（Block third-party static spamvertising links.）<br />● ##a[href`*`="clget.jp/"]|
|2011-11-18            |204 No Content レスポンスを返すリクエストをブロック（Block requests returning 204 responses with the Paranoid subscription.）<br />● `_`204`|`|
|2011-11-17            |バナー広告をブロック（Block banner ADs.）<br />● /Ad300x600.|
|2011-11-17            |[blog のコメント](http://d.hatena.ne.jp/k2jp/20081108/1226133004) で vega 氏指摘の gmail.com での不具合を否定条件を追加して回避（Added negative condition to avoid false positives at gmail.com, reported by vega at [blog comments](http://d.hatena.ne.jp/k2jp/20081108/1226133004).）<br />● ##.ads:not(.adn) -> ##.ads:not(.adf):not(.adn)|
|2011-11-17            |トラッキング目的と思われるクッキー付き 1x1 画像をブロック（Block 1x1 images with tracking cookies.）<br />● `|``|`h.live.com`^`|
|2011-11-17            |バナー広告をブロック（Block banner ADs.）<br />● /Ad160x600.|
|2011-11-17            |広告の iframe もしくは box を非表示（Hide AD iframe or box.）<br />● vector.co.jp###PCSHOP`_`listAD<br />● vector.co.jp###special-box|
|2011-11-17            |ポップアップ広告ランディングページをブロック（Block a popup AD langing page.）<br />● `|``|`ban-ban-boin.com`^`$popup|
|2011-11-17            |サードパーティのフラッシュバナー広告をブロック（Block third-party Flash banners.）<br />● `|``|`banner-typemessage.com`^`$third-party|
|2011-11-17            |ポップアップ広告ランディングページになっている linkbucks.com の別名ドメインをブロック（Block a popup landing page and alias domain of linkbucks.com .）<br />● `|``|`tinybucks.net`^`$popup|
|2011-11-17            |サードパーティのギャンブル広告画像をブロック（Block third-party gambling AD images.）<br />● `|``|`images4us.com`^`|
|2011-11-16            |効果がなかった非表示要素フィルタを削除（Eliminated a useless element-hiding filter.）<br />● ~~dailymotion.com##.masscast`_`box~~|
|2011-11-16            |広告をブロック（Block ADs.）<br />● ?view=ad&|
|2011-11-16            |右カラム最上部の広告を非表示（Hide ADs at the top of right column.）<br />● dailymotion.com##.masscast`_`box|
|2011-11-16            |1x1 画像を使ったトラッキング等をブロック（Block 1x1 image trackings.）<br />● `|``|`nc-log.excite.co.jp`^`|
|2011-11-16            |広告をブロック（Block ADs.）<br />● /userad.|
|2011-11-16            |サードパーティのアクセス解析をブロック（Block third-party analytics reported via Issue Report.）<br />● `|``|`con-v.jp`^`$third-party<br />● /convcast.$script|
|2011-11-16            |アクセス解析をブロック（Block analytics.）<br />● /analys.$script|
|2011-11-16            |テキスト広告リンクを非表示（Hide text AD links.）<br />● urlvoid.com###content > `*`[style`^`="text-align.）<br />● center;"]|
|2011-11-16            |fout.jp への 1x1 画像を使ったトラッキングや Cookie トラッキングを含むサードパーティの iframe 広告生成スクリプトをブロック（Block third-party iframe AD generators and cookie or 1x1 image tracking. The latter leads to fout.jp .）<br />● `|``|`adm.shinobi.jp`^`|
|2011-11-14            |パラノイドフィルタ購読でニコ動プレーヤーを最大化できない不具合の原因フィルタをコメントアウト（Commented out a filter in the Paranoid subscription wchich cause false positive at www.nicovideo.jp. With the filter, enlarging player fails.）<br />● `|``|`nimg.jp/js/watch.$script -> ! `|``|`nimg.jp/js/watch.$script|
|2011-11-14            |広告をブロック（Block ADs.）<br />● /adserving/`*`|
|2011-11-14            |anchorfree.com の別名ドメインを配信用に使ったバナー広告生成スクリプトや iframe 広告をブロック（Block banner AD generators or iframe ADs produced by anchorfree.com .）<br />● `|``|`a433.com`^`$third-party<br />● `|``|`rss2search.com`^`$third-party|
|2011-11-14            |広告を非表示（Hide box ADs.）<br />● ###boxad<br />● ###boxad1<br />● ##.boxad|
|2011-11-14            |広告生成スクリプトをブロック（Block ADs.）<br />● /AdLoader.|
|2011-11-14            |トラッキング用プラグインと統計プラグインをブロック（Block tracking and statistics plugins.）<br />● /comscorePlugin.<br />● /omniturePlugin.<br />● /statisticsPlugin.|
|2011-11-14            |[Sucuri SiteCheck](http://sitecheck.sucuri.net/scanner/) でスキャンすると [MW:IFRAME:HD202](http://sucuri.net/malware/malware-entry-mwiframehd202) というマルウェア感染判定される [悪名高い](http://www.mywot.com/en/scorecard/buzzfeed.com) ドメインとその別名ドメインをブロック（Block third-party [notorious](http://www.mywot.com/en/scorecard/buzzfeed.com) domain and its alias. [Sucuri SiteCheck](http://sitecheck.sucuri.net/scanner/) says buzzfeed.com is infected with malware called [MW:IFRAME:HD202](http://sucuri.net/malware/malware-entry-mwiframehd202).）<br />● `|``|`buzzfeed.com`^`$third-party<br />● `|``|`buzzfed.com`^`|
|2011-11-14            |doubleclick.net と scorecardresearch.com へのリクエストを生成するスクリプトをブロック（Block AD scripts leading to doubleclick.net and scorecardresearch.com<br />● quantserve.com.）<br />● /tii`_`ads.$script|
|2011-11-14            |Urchin Tracking Module 付きバナーをパラノイドフィルタ購読で非表示（Block banner links with UTM with the Paranoid subscription.）<br />● ##a[href`*`="utm`_`medium=banner"]<br />● ##a[href`*`="utm`_`medium=banner"]<br />● ##a[href`*`="utm`_`medium=banner"]<br />● ##a[href`*`="utm`_`medium=banner"]|
|2011-11-14            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`overclockers.co.uk/home`_`banners/|
|2011-11-14            |@dullneko 報告の静的なブロック広告とそのリンクを非表示（Hide static block ADs, repoted by @dullneko via Issue Report.）<br />● bing.com##`*`[class`^`="sb`_`ads"]<br />● ##a[href`*`="//rd.listing.yahoo.co.jp"]|
|2011-11-13            |インライン記述された ajax による広告バナーリクエストをブロック（Block ajax AD banner requests, reported via Issue Report.）<br />● `|``|`infosecisland.com/bannershow/zone/|
|2011-11-13            |広告バナーのリンクを非表示（Hide AD banner links.）<br />● ##a[href`*`="/bannerclick/"]|
|2011-11-13            |外部ドメインへのリクエストを生成するスクリプトをパラノイドフィルタ購読でブロック（Block generators to external domains with the Paranoid subscription.）<br />● `|``|`nimg.jp/js/nicopedia.$script<br />● `|``|`nimg.jp/js/nicommons.$script|
|2011-11-13            |[試験的]広告とアクセス解析を含むスクリプトをパラノイドフィルタ購読でブロック（Block scripts including ADs and UTM with the Paranoid subscription EXPERIMENTALLY.）<br />● `|``|`simg.jp/public/inc/watch`_`cb.$script<br />● `|``|`simg.jp/public/inc/watch.$script<br />● `|``|`simg.jp/public/inc/common`_`cb.$script<br />● `|``|`simg.jp/public/inc/user-press-tool.$script<br />● `|``|`nimg.jp/js/watch.$script|
|2011-11-13            |ドメイン指定範囲の微調整（Minor adjustment.）<br />● `|``|`res.nimg.jp/swf/appli/$domain=~app.nicovideo.jp -> `|``|`nimg.jp/swf/appli/$domain=~app.nicovideo.jp|
|2011-11-12            |ヘッダーにあるフィルタ購読の英語名を微調整（Minor fix in the subscription file header.）<br />● ! Japanese Filter -> ! ABP Japanese Filters<br />● ! Japanese Paranoid Filter -> ! ABP Japanese Paranoid Filters|
|2011-11-12            |[@factorymark](https://twitter.com/#!/factorymark/status/135304261411151872)（と Issue Report）報告の Gmail 不具合が確認できたので、否定条件を追加して回避した（Thanks to [@factorymark](https://twitter.com/#!/factorymark/status/135304261411151872) and IssueReport, added a negative condition to avoid a false positive..）<br />● ##.ads -> ##.ads:not(.adn)|
|2011-11-12            |トップページのメインカラム上部に位置するバナー広告をブロック・非表示（Block top banners in the main column.）<br />● `|``|`rakuten.co.jp/com`^``*`/liquidbanner/<br />● `|``|`rakuten.co.jp`^``*`/message/flash/<br />● rakuten.co.jp###sc`_`lidAdd`_`js`_`banner|
|2011-11-12            |eloqua.com の 1x1 画像を使ったトラッキングをブロック（Block 1x1 image trackers by eloqua.com .）<br />● /elqcfg.$script<br />● /elqimg.$script<br />● /elqimg2.$script|
|2011-11-12            |誤作動を避けるためドメイン例外を追加（Added domain exception to avoid false positives.）<br />● ##`*`[class`^`="ad-"]:not(body):not(input):not(.ad-wallpaper) -> ~vmware.com##`*`[class`^`="ad-"]:not(body):not(input):not(.ad-wallpaper)|
|2011-11-11            |ボックス型広告を非表示（Hide AD boxes.）<br />● ##.AdArea<br />● ##.adArea<br />● ##.adarea<br />● ###AdArea<br />● ###adarea<br />● ##`*`[class$="`_`ad1"]:not(body):not(input)|
|2011-11-11            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`file.cbs.co.kr`^`|
|2011-11-11            |サードパーティの iframe 広告生成スクリプトをブロック（Block third-party iframe AD generators.）<br />● `|``|`about.co.kr`^`$third-party|
|2011-11-11            |Flash 広告をブロック（Block flash ADs.）<br />● `|``|`nad.cbs.co.kr`^`|
|2011-11-11            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`ationnet.co.kr`^`$third-party<br />● `|``|`ationnet.com`^`$third-party<br />● `|``|`interworksmedia.co.kr`^`$third-party|
|2011-11-11            |誤作動を避けるためドメイン例外を追加（Added domain exception to avoid false positives, reported via IssueReport.）<br />● ~video.fc2.com,~kukuru.yahoo.co.jp##`*`[id`*`="`_`ad`_`"]:not([id`*`="no`_`ad"]):not([class`^`="artical"]):not(body):not(input) -> ~video.fc2.com,~nocutnews.co.kr,~kukuru.yahoo.co.jp##`*`[id`*`="`_`ad`_`"]:not([id`*`="no`_`ad"]):not([class`^`="artical"]):not(body):not(input)|
|2011-11-11            |サードパーティ広告をブロック（Block third-party ADs.）<br />● /js`_`ad`_`pop?<br />● /js`_`in`_`text`_`ads?<br />● /js`_`mobile`_`redirect?<br />● /js`_`overlay`_`ad?<br />● /iframe`_`cm`_`|
|2011-11-11            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`hotmatch.com`^`$third-party|
|2011-11-11            |datawave.co.kr の サードパーティ・インテキスト広告をブロック（Block third-party in-text ADs by datawave.co.kr, reported via IssueReport.）<br />● `|``|`contentlink.co.kr`^`$third-party<br />● `|``|`keywordlink.co.kr`^`$third-party|
|2011-11-11            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`wec.co.kr`^`$third-party<br />● `|``|`ad-ya.net`^`|
|2011-11-11            |不可視もしくは広告の iframe をブロック（Block invisible or AD iframes.）<br />● `|``|`daum.net`^`$third-party -> `|``|`daum.net`^`$third-party,subdocument|
|2011-11-11            |[悪名高い](http://google.com/safebrowsing/diagnostic?site=daum.net) ドメインからのサードパーティ・アクセス解析をブロック（Block third-party analytics from a [notorious](http://google.com/safebrowsing/diagnostic?site=daum.net) domain.）<br />● `|``|`daum.net`^`$third-party|
|2011-11-11            |誤作動を避けるためホワイトリストに追加及びドメイン例外にも追加（Added to the whitelist and added domain exception to avoid false positives.）<br />● @@`|``|`images.apple.com`^``*`/promo`_`$domain=apple.com<br />● ##.promos -> ~apple.com##.promos|
|2011-11-11            |アクセス解析をブロック（Block analytics.）<br />● `|``|`metrics.apple.com`^`<br />● `|``|`securemetrics.apple.com`^`<br />● `|``|`apple.com/metrics/|
|2011-11-10            |mail.ru へのリクエストを生成するサードパーティスクリプトをブロック（Block third-party generators leading to mail.ru .）<br />● `|``|`odnoklassniki.ru`^``*`scriptToolbar.$script|
|2011-11-09            |ドメイン例外を追加して、クラス名が adv で気象情報テーブルの注意報が消えてしまう不具合を回避（Added domain exception to avoid false positives eliminating table contents of TYUI-HO, reported via Issue Report.）<br />● ##.adv -> ~jma.go.jp##.adv|
|2011-11-09            |Omniture SiteCatalyst とその AB テスト用スクリプトをブロック（Block Omniture SiteCatalyst and its AB testing.）<br />● `|``|`rakuten.co.jp/share/wat/|
|2011-11-08            |キャンペーンを非表示（Hide campaign block.）<br />● nikkeibp.co.jp##.media-campaign|
|2011-11-08            |キャンペーンバナーをブロック（Block campaign banners.）<br />● `|``|`nikkeibp.co.jp`^``*``_`campaign`_`|
|2011-11-08            |低速フィルタをコメントアウト（Commented out slow filters.）<br />● /js/ad- -> ! /js/ad-<br />● /js/ad. -> ! /js/ad.<br />● /js/ad/`*` -> ! /js/ad/`*`<br />● /js/ad? -> ! /js/ad?<br />● /js/ad`_` -> ! /js/ad`_`<br />● /ad.js -> ! /ad.js<br />● /at.js.$script -> ! /at.js.$script<br />● /ea.js -> ! /ea.js<br />● /is`_`sc`_`$script -> ! /is`_`sc`_`$script<br />● /js.ng/`*` -> ! /js.ng/`*`<br />● /js/dw.js -> ! /js/dw.js<br />● `|``|`ws.md`^`$third-party -> ! `|``|`ws.md`^`$third-party|
|2011-11-07            |veoh.com のポップアップ広告とそのランディングページ himawari-group.co.jp をブロック（Block popup ADs at veoh.com leading to himawari-group.co.jp .）<br />● `|`http:$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com -> `|`http:$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com`|`veoh.com<br />● `|``|`himawari-group.co.jp`^`$popup,image,~image<br />● `|``|`himawari-group.co.jp/ad/|
|2011-11-07            |iframe オプションを追加（Added an iframe option.）<br />● /rss.$script -> /rss.$script,subdocument<br />● /rss1.$script -> /rss1.$script,subdocument<br />● /rss2.$script -> /rss2.$script,subdocument<br />● /rss3.$script -> /rss3.$script,subdocument|
|2011-11-07            |動的なバナー広告をブロック（Block dynamic banner ADs.）<br />● &banner`_`link=<br />● &banner`_`url=<br />● ?banner`_`link=<br />● ?banner`_`url=|
|2011-11-07            |キーワード関連リンクを自動生成してマウスオーバーでポップアップする広告スクリプト等をブロック（Block keyword auto popup AD link generators by linkad.jp.）<br />● `|``|`linkad.jp`^``*`preview.$script<br />● `|``|`linkad.jp/tools/$object<br />● /bannerLinkClickHandle?<br />● /customerIsLegality?<br />● /mouseoverTriggerHandle?<br />● /pageKeywordClickHandle?<br />● /swf`_`flv`_`play`_`pre.$object|
|2011-11-05            |ヘッダー広告を非表示（Hide header ADs.）<br />● ##.headerPR<br />● ###headerPR|
|2011-11-05            |サードパーティの [悪名高い](http://www.siteadvisor.com/sites/fastpic.ru/msgpage) 画像アップローダーをブロック。アップロードされた画像は warez 系サイトで使用されている（Block third-party [notorious](http://www.siteadvisor.com/sites/fastpic.ru/msgpage) image uploader. Uploaded images are used for fraudulent ADs.）<br />● `|``|`fastpic.ru`^`$third-party|
|2011-11-05            |フィルタをシンプル化（Merged into a simplified filter.）<br />● /ajs.php?zoneid= -> .php?zoneid=<br />● /avw.php?zoneid= -> .php?zoneid=<br />● /iml.php?zoneid= -> .php?zoneid=<br />● /pop.php?zoneid= -> .php?zoneid=|
|2011-11-05            |パラノイドフィルタ購読のスローフィルタ警告を回避（Adjusted to avoid slow filter warnings in the paranoid subscription.）<br />● `*`$donottrack,image,~image -> `|`http:`*`$donottrack,image,~image<br />● `*`$donottrack,image,~image -> `|`https:`*`$donottrack,image,~image|
|2011-11-05            |広告をブロック（Block ADs.）<br />● /popad/`*`<br />● /popads/`*`<br />● /iml.php?zoneid=|
|2011-11-05            |サードパーティの iframe ポルノ系広告をブロック（Block third-party iframe porno ADs.）<br />● `|``|`adedy.com`^`$third-party|
|2011-11-05            |広告をブロック（Block ADs.）<br />● /pop.php?zoneid=|
|2011-11-05            |魅力的な女性付き Microsoft のメッセンジャーサービスを偽装した広告をブロック（Block third-party fraudulent ADs pretending MSN or Windows Live Messenger with women photos.）<br />● `|``|`trafficbroker.com`^`$third-party<br />● /TrafficBroker/`*`|
|2011-11-05            |iframe バナー広告をブロック（Block iframe banner ADs.）<br />● /iframe`_`btn`_`banner?|
|2011-11-05            |バナー広告をブロック（Block banner ADs.）<br />● /banads/`*`|
|2011-11-05            |サードパーティのポルノ系バナー広告をブロック（Block third-party porno banners.）<br />● `|``|`sexas.us`^`$third-party|
|2011-11-05            |サードパーティの [悪名高い](http://www.siteadvisor.com/sites/hey.lt/msgpage) ドメインをブロック（Block a third-party [notorious](http://www.siteadvisor.com/sites/hey.lt/msgpage) domain.）<br />● `|``|`hey.lt`^`$third-party|
|2011-11-05            |サードパーティで [悪名高い1](http://www.mywot.com/en/scorecard/raidrush.ws) [悪名高い2](http://www.siteadvisor.com/sites/raidrush.ws/msgpage) ドメインをブロック（Block a third-party [notorious1](http://www.mywot.com/en/scorecard/raidrush.ws) [notorious2](http://www.siteadvisor.com/sites/raidrush.ws/msgpage) domain .）<br />● `|``|`raidrush.ws`^`$third-party|
|2011-11-05            |無関係のオンラインチャットのドメインからなぜか配信されるサードパーティのサムネイル画像をブロック（Block a third-party thumbnails from online chat domain!?.）<br />● `|`http://i1.6.cn`^`|
|2011-11-05            |サードパーティのアフィリエイトのビデオリンクをブロック（Block third-party affiliated video links.）<br />● `|``|`videozer.com`^`$third-party|
|2011-11-05            |cpro 関連の JSON 広告データをブロック（Block third-party json AD data related to cpro .）<br />● `|``|`pos.baidu.com`^`|
|2011-11-05            |blog.sina.com.cn で起こる非表示要素フィルタの不具合を否定条件を追加することで回避（Added negative condition to avoid false positives at blog.sina.com.cn , reported via Issue Report.）<br />● ~video.fc2.com,~kukuru.yahoo.co.jp##`*`[id`*`="`_`ad`_`"]:not(body):not(input):not([id`*`="no`_`ad"]) -> ~video.fc2.com,~kukuru.yahoo.co.jp##`*`[id`*`="`_`ad`_`"]:not([id`*`="no`_`ad"]):not([class`^`="artical"]):not(body):not(input)|
|2011-11-04            |重複フィルタの整理（Eliminated, merged or rearranged duplicated filters.）<br />● ~~coojin.com###ad`_`right~~<br />● ~~coojin.com###ad`_`top~~<br />● ~~blog.goo.ne.jp###mod-advertising~~<br />● ~~blog.goo.ne.jp##div.mod-entry-set-goo-ad~~<br />● web-tan.forum.impressrd.jp###textad-top -> ###textad-top<br />● web-tan.forum.impressrd.jp##div.textad-top -> ##.textad-top<br />● mainichi.jp##.Ad -> ##.Ad<br />● ###Ad<br />● mapion.co.jp###adTop -> ###adTop<br />● ##.adTop<br />● oreilly.co.jp##.adv -> ##.adv<br />● ###adv<br />● jp.reuters.com###bannerad -> ###bannerad<br />● ###bannerAd<br />● ~~jp.reuters.com##.bannerad~~<br />● ~~security-next.com##.text`_`ad`_`link~~<br />● security-next.com##.prtxt -> ##.prtxt<br />● ###prtxt<br />● smashinghub.com##.adleft -> ##.adleft<br />● ##.adLeft<br />● ###adleft<br />● ###adLeft<br />● smashinghub.com##.adright -> ##.adright<br />● ##.adRight<br />● ###adright<br />● ###adRight|
|2011-11-04            |サイドカラムのバナー広告を非表示（Hide banner ADs in the side column.）<br />● wsj.com##.adSummary|
|2011-11-04            |接尾辞の派生型を追加（Added more derivatives.）<br />● -linkads-<br />● -linkads.<br />● -linkads/<br />● -linkads?<br />● -linkads`_`<br />● /linkads-<br />● /linkads.<br />● /linkads/`*`<br />● /linkads?<br />● /linkads`_`|
|2011-11-04            |不具合を避けるためパラノイドフィルタ購読にホワイトリストを追加（Added to the whitelist in the paranoid subscription to avoid false positives.）<br />● @@`|``|`addons.mozilla.net/media/`*`/stats-min.|
|2011-11-04            |不具合を避けるためパラノイドフィルタ購読にドメイン例外を追加（Added a domain exception in the paranoid subscription to avoid false positives.）<br />● /stats`_` -> /stats`_`$domain=~blog.mozilla.com|
|2011-11-04            |記事末尾の PR ボックスを非表示（Hide PR box at the article footer.）<br />● business.nikkeibp.co.jp##.magGuidance3|
|2011-11-03            |iframe をオーバーレイさせて rightsnetwork.net の「RightsNetwork Media Plug-In」のインストールを促すスクリプトをブロック（Block an iframe overlay generator leading to rightsnetwork.net asking you to install useless ADware named RightsNetwork Media Plug-In.）<br />● `|``|`artemisweb.jp/sall.$script|
|2011-11-03            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`rightsnetwork.net`^`$third-party|
|2011-11-03            |サードパーティの iframe を使ったテキスト広告をブロック（Block third-party iframe text ADs.）<br />● `|``|`10clicks.com`^`$third-party|
|2011-11-03            |サードパーティへの静的な広告リンクを非表示（Hide third-party static AD links.）<br />● ##a[href`*`="//click.dtiserv2.com/"]|
|2011-11-02            |フォーラムのヘッダーバナーを非表示（Hide header banners at forums.）<br />● ustream.tv###getStartedBanner|
|2011-11-02            |スポンサードサーチの広告ボックスを非表示（Hide blank sponsored search AD box.）<br />● excite.co.jp###popular`_`keywords`_`main|
|2011-11-02            |スポンサードサーチのデータをブロック（Block data source of sponsored search AD box.）<br />● `|``|`excite.co.jp/search/popular`_`keywords/feed/|
|2011-11-02            |revsci.net へのリクエストを生成及びトラッキングクッキーを生成するスクリプトをブロック（Block generators leading to revsci.net, and cookie trackings.）<br />● `|``|`excite.co.jp/jp/asi/|
|2011-11-02            |静的なゲーム広告を非表示（Hide static game AD boxes.）<br />● excite.co.jp###gameRanking|
|2011-11-01            |広告をブロック（Block ADs.）<br />● -linkad-<br />● -linkad.<br />● -linkad/<br />● -linkad?<br />● -linkad`_`<br />● /linkad-<br />● /linkad.<br />● /linkad/`*`<br />● /linkad?<br />● /linkad`_`|
|2011-10-30            |フィルタ最適化（Mofified to be optimized filters.）<br />● `|``|`i.ua`^`$third-party -> `|`http://`*`.i.ua`^`$third-party<br />● `|``|`s3.ua`^` -> `|`http://s3.ua`^`|
|2011-10-30            |[悪名高い](http://www.mywot.com/en/scorecard/iperceptions.com) サードパーティのカスタマー調査をブロック（Block [notorious](http://www.mywot.com/en/scorecard/iperceptions.com) third-party customer surveys.）<br />● `|``|`iperceptions.com`^`$third-party|
|2011-10-30            |[悪名高い](http://google.com/safebrowsing/diagnostic?site=clickability.com) サードパーティのクッキー付きで帰ってくるパラメータ付き 1x1 画像リクエストをブロック（Block [notorious](http://google.com/safebrowsing/diagnostic?site=clickability.com) third-party 1x1 images with analytics parameters and tracking cookies.）<br />● `|``|`clickability.com`^`$third-party|
|2011-10-30            |フィルタ最適化に対応（Added protocol fragments to avoid slow filters.）<br />● `*`$image,script,subdocument,object,object-subrequest,ping,xmlhttprequest,domain=ime.nu`|`ime.st -> `|`http:$image,script,subdocument,object,object-subrequest,ping,xmlhttprequest,domain=ime.nu`|`ime.st<br />● `*`$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com -> `|`http:$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com|
|2011-10-29            |サードパーティのフラッシュ広告をブロック（Block third-party flash ADs.）<br />● `|``|`cybermedia.com.vn`^`$third-party|
|2011-10-29            |[悪名高い](http://google.com/safebrowsing/diagnostic?site=vatgia.com) サードパーティ iframe 広告をブロック（Block third-party [notorious](http://google.com/safebrowsing/diagnostic?site=vatgia.com) iframe ADs.）<br />● `|``|`vatgia.com`^`|
|2011-10-29            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`admaxasia.com`^`|
|2011-10-29            |innity.com の別名ドメインをブロック（Block alias domains of innity.com .）<br />● `|``|`advenueplatform.com`^`$third-party<br />● `|``|`innityserve.net`^`<br />● `|``|`innity.net`^`|
|2011-10-29            |OpenX の広告スクリプトをブロック（Block OpenX AD scripts.）<br />● /delivery/fl.|
|2011-10-29            |クッキー付き画像によるトラッキングをブロック（Block tracking images with cookie.）<br />● `|``|`tns-counter.ru`^`|
|2011-10-29            |カバー率アップ（Block more.）<br />● .beacon?<br />● .beacons?<br />● .metrics?|
|2011-10-29            |adriver.ru をブロック（Block adriver.ru .）<br />● .adriver.|
|2011-10-29            |パラノイドフィルタ購読を補強（Block more with the paranoid subscription .）<br />● -log?<br />● -stats?<br />● -track?<br />● -tracker?<br />● -tracking?<br />● .log?<br />● .stats?<br />● .track?<br />● .tracker?<br />● .tracking?<br />● /log?<br />● /logger?<br />● /track?<br />● /tracker?<br />● /trackers-<br />● /trackers?<br />● /trackers`_`<br />● /tracking?<br />● `_`log?<br />● `_`stats?<br />● `_`track-<br />● `_`track?<br />● `_`track`_`<br />● `_`tracker?<br />● `_`tracking?<br />● /s`_`code-$script<br />● /s`_`code?$script<br />● /s`_`code2-$script<br />● /s`_`code2?$script<br />● `_`s`_`code-$script<br />● `_`s`_`code?$script<br />● `_`s`_`code2-$script<br />● `_`s`_`code2?$script|
|2011-10-29            |adriver.ru 生成スクリプトをブロック（Block adriver.ru generators.）<br />● /adriver-<br />● /adriver.<br />● /adriver/`*`<br />● /adriver?<br />● /adriver`_`|
|2011-10-28            |誤作動を避けるためにドメイン例外を追加（Fixed false positives `|``|`res.nimg.jp/swf/appli/ -> `|``|`res.nimg.jp/swf/appli/$domain=~app.nicovideo.jp|
|2011-10-28            |レコメンドリンクを非表示（Hide recommended links.）<br />● sourceforge.net##.recommended|
|2011-10-28            |フィルタ最適化（Modified to be a faster filter.）<br />● `|``|`ad-v.jp`^`$third-party -> `|``|`web-jp.ad-v.jp`^`|
|2011-10-28            |フィルタ最適化（Modified to be a faster filter.）<br />● `|``|`51.la`^`$third-party -> `|``|`users.51.la`^`|
|2011-10-28            |フィルタ最適化（Modified to be faster filters.）<br />● /pr`_`ad- -> .biz/pr`_`ad-<br />● /pr`_`ad. -> .biz/pr`_`ad.<br />● /pr`_`ad/`*` -> .biz/pr`_`ad/`*`<br />● /pr`_`ad? -> .biz/pr`_`ad?<br />● /pr`_`ad`_` -> .biz/pr`_`ad`_`<br />● /pr`_`ad- -> .com/pr`_`ad-<br />● /pr`_`ad. -> .com/pr`_`ad.<br />● /pr`_`ad/`*` -> .com/pr`_`ad/`*`<br />● /pr`_`ad? -> .com/pr`_`ad?<br />● /pr`_`ad`_` -> .com/pr`_`ad`_`<br />● /pr`_`ad- -> .net/pr`_`ad-<br />● /pr`_`ad. -> .net/pr`_`ad.<br />● /pr`_`ad/`*` -> .net/pr`_`ad/`*`<br />● /pr`_`ad? -> .net/pr`_`ad?<br />● /pr`_`ad`_` -> .net/pr`_`ad`_`<br />● /pr`_`ad- -> .org/pr`_`ad-<br />● /pr`_`ad. -> .org/pr`_`ad.<br />● /pr`_`ad/`*` -> .org/pr`_`ad/`*`<br />● /pr`_`ad? -> .org/pr`_`ad?<br />● /pr`_`ad`_` -> .org/pr`_`ad`_`|
|2011-10-27            |フィルタ最適化（Modified to be a faster filter.）<br />● &ad`_`id= -> &ad`_`id=CRN`_`|
|2011-10-27            |なぜか古いバージョンを使っているユーザーがいて、不具合レポート内容がおかしいのでこれを排除するため最低動作バージョンを 1.3 -> 1.3.10 に変更（Update Adblock Plus supported version from 1.3 to 1.3.10 to reduce annoying Issue Reporters.）<br />● `[`Adblock Plus 1.3`]` -> `[`Adblock Plus 1.3.10`]`|
|2011-10-27            |ポップアップ広告ランディングページを [1.3.11a](https://adblockplus.org/en/development-builds#installation) 向け記法を使ってブロック（Block a popup AD landing page.）<br />● `|``|`vador.com`^`$popup|
|2011-10-27            |サードパーティのカウンタースクリプトをブロック（Block third-party counter scripts.）<br />● `|``|`123compteur.com`^`$third-party|
|2011-10-27            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`netavenir.com`^`$third-party|
|2011-10-27            |広告をブロック（Block ADs.）<br />● `|``|`nicovideo.jp/res/js/ad`_`|
|2011-10-27            |広告をブロック（Block ADs.）<br />● /image/ad?<br />● /images/ad?<br />● /ad/banner?<br />● /ad/iframe-<br />● /ad/iframe.<br />● /ad/iframe?<br />● /ad/iframe`_`<br />● /ad/iframes-<br />● /ad/iframes.<br />● /ad/iframes?<br />● /ad/iframes`_`<br />● /ad/image?<br />● /ad/images?<br />● /ad/index-<br />● /ad/index/`*`<br />● /ad/index?<br />● /ad/index`_`<br />● /ad/load`_`ad?<br />● /ad/pr`_`img-<br />● /ad/pr`_`img.<br />● /ad/pr`_`img?<br />● /ad/pr`_`img`_`<br />● /ad/preview-<br />● /ad/preview.<br />● /ad/preview?<br />● /ad/preview`_`<br />● /ad`_`agency-<br />● /ad`_`agency.<br />● /ad`_`agency?<br />● /ad`_`agency`_`<br />● /ad`_`area?<br />● /ad`_`banner?<br />● /ad`_`bottom-<br />● /ad`_`bottom.<br />● /ad`_`bottom/`*`<br />● /ad`_`bottom?<br />● /ad`_`box?<br />● /ad`_`common-<br />● /ad`_`common/`*`<br />● /ad`_`common?<br />● /ad`_`common`_`<br />● /ad`_`iframe?<br />● /ad`_`iframes-<br />● /ad`_`iframes.<br />● /ad`_`iframes/`*`<br />● /ad`_`iframes?<br />● /ad`_`iframes`_`<br />● /ad`_`image?<br />● /ad`_`images?<br />● /ad`_`img?<br />● /ad`_`imgs-<br />● /ad`_`imgs.<br />● /ad`_`imgs/`*`<br />● /ad`_`imgs?<br />● /ad`_`imgs`_`<br />● /ad`_`insight-<br />● /ad`_`insight.<br />● /ad`_`insight?<br />● /ad`_`insight`_`<br />● /ad`_`keyword-<br />● /ad`_`keyword.<br />● /ad`_`keyword/`*`<br />● /ad`_`keyword?<br />● /ad`_`layout?<br />● /ad`_`parts-<br />● /ad`_`parts/`*`<br />● /ad`_`parts?<br />● /ad`_`parts`_`<br />● /ad`_`plugin?<br />● /ad`_`statistics?<br />● /ad`_`timer-<br />● /ad`_`timer/`*`<br />● /ad`_`timer?<br />● /ad`_`timer`_`<br />● /ad`_`top-<br />● /ad`_`top.<br />● /ad`_`top/`*`<br />● /ad`_`top?<br />● /ad`_`view-<br />● /ad`_`view/`*`<br />● /ad`_`view?<br />● /ad`_`view`_`<br />● /adbanner?<br />● /adbanners-<br />● /adbanners.<br />● /adbanners/`*`<br />● /adbanners?<br />● /adbanners`_`<br />● /adclick-<br />● /adclick/`*`<br />● /adclick?<br />● /adclick`_`<br />● /adclicks-<br />● /adclicks.<br />● /adclicks/`*`<br />● /adclicks?<br />● /adclicks`_`<br />● /adcontrol?<br />● /adframe?<br />● /adframes-<br />● /adframes.<br />● /adframes/`*`<br />● /adframes?<br />● /adframes`_`<br />● /adFunction?<br />● /adgetter?<br />● /adinfo?<br />● /adlayer-<br />● /adlayer/`*`<br />● /adlayer?<br />● /adlayer`_`<br />● /adlayers-<br />● /adlayers.<br />● /adlayers/`*`<br />● /adlayers?<br />● /adlayers`_`<br />● /adListing?<br />● /adListings?<br />● /adlog-<br />● /adlog/`*`<br />● /adlog?<br />● /adlog`_`<br />● /adnetwork-<br />● /adnetwork.<br />● /adnetwork/`*`<br />● /adnetwork?<br />● /adnetwork`_`<br />● /adnetworks-<br />● /adnetworks/`*`<br />● /adnetworks?<br />● /adnetworks`_`<br />● /adparts?<br />● /adPlayer?<br />● /adplugin?<br />● /adplugins-<br />● /adplugins.<br />● /adplugins/`*`<br />● /adplugins?<br />● /adplugins`_`<br />● /ads-common-<br />● /ads-common/`*`<br />● /ads-common?<br />● /ads-common`_`<br />● /ads-iframe.<br />● /ads-iframe/`*`<br />● /ads-iframe?<br />● /ads-iframe`_`<br />● /ads-iframes-<br />● /ads-iframes.<br />● /ads-iframes/`*`<br />● /ads-iframes?<br />● /ads-iframes`_`<br />● /ads-<br />● /ads`_`<br />● /adscore-<br />● /adscore.<br />● /adscore/`*`<br />● /adscore?<br />● /adscore`_`<br />● /adscores-<br />● /adscores.<br />● /adscores?<br />● /adscores`_`<br />● /adserve?<br />● /adserver?<br />● /adshow-<br />● /adshow.<br />● /adshow/`*`<br />● /adshow`_`<br />● /adspace-<br />● /adspace.<br />● /adspace?<br />● /adspace`_`<br />● /adspaces-<br />● /adspaces.<br />● /adspaces/`*`<br />● /adspaces?<br />● /adspaces`_`<br />● /AdStatic-<br />● /AdStatic.<br />● /AdStatic?<br />● /AdStatic`_`<br />● /AdStatics-<br />● /AdStatics.<br />● /AdStatics/`*`<br />● /AdStatics?<br />● /AdStatics`_`<br />● /adstream?<br />● /adsystem-<br />● /adsystem/`*`<br />● /adsystem?<br />● /adsystem`_`<br />● /adsv-<br />● /adsv.<br />● /adsv?<br />● /adsv`_`<br />● /adtext-<br />● /adtext/`*`<br />● /adtext?<br />● /adtext`_`<br />● /adtrack-<br />● /adtrack/`*`<br />● /adtrack?<br />● /adtrack`_`<br />● /adv?<br />● /advert-<br />● /advert.<br />● /advert?<br />● /advert`_`<br />● /advertise?<br />● /advertisement?<br />● /adview?<br />● /adx-<br />● /adx/`*`<br />● /adx?<br />● /adx`_`<br />● /aff-$third-party<br />● /aff/`*`$third-party<br />● /aff?$third-party<br />● /aff`_`$third-party<br />● /affiliate?$third-party<br />● /affiliatebanner-<br />● /affiliatebanner.<br />● /affiliatebanner?<br />● /affiliatebanner`_`<br />● /affiliatebanners-<br />● /affiliatebanners.<br />● /affiliatebanners?<br />● /affiliatebanners`_`<br />● /affiliates/`*` -> /affiliates/`*`$third-party<br />● /affiliates-$third-party<br />● /affiliates.$third-party<br />● /affiliates?$third-party<br />● /affiliates`_`$third-party<br />● /analysis?$third-party<br />● /analytics? -> /analytics?$third-party<br />● /banner`_`iframe-<br />● /banner`_`iframe/`*`<br />● /banner`_`iframe?<br />● /banner`_`iframe`_`<br />● /banner`_`iframes-<br />● /banner`_`iframes.<br />● /banner`_`iframes/`*`<br />● /banner`_`iframes?<br />● /banner`_`iframes`_`<br />● /bnr/pr?<br />● /cgi-bin/ad-<br />● /cgi-bin/ad.<br />● /cgi-bin/ad?<br />● /cgi-bin/ad`_`<br />● /chartbeat-<br />● /chartbeat/`*`<br />● /chartbeat?<br />● /chartbeat`_`<br />● /click`_`count-<br />● /click`_`count?<br />● /click`_`count`_`<br />● /clickheat?<br />● /clicklog-<br />● /clicklog/`*`<br />● /clicklog?<br />● /clicklog`_`<br />● /clickstream?<br />● /clicktale?<br />● /comscore?<br />● /coremetrics?<br />● /counter-$~image<br />● /counter?$~image<br />● /counter`_`$~image<br />● /customads-<br />● /customads.<br />● /customads?<br />● /customads`_`<br />● /customad-<br />● /customad.<br />● /customad/`*`<br />● /customad?<br />● /customad`_`<br />● /doubleclick?<br />● /foresee?$script<br />● /foresee`_`$script<br />● /gemius-<br />● /gemius?<br />● /gemius`_`<br />● /get`_`banner-<br />● /get`_`banner?<br />● /get`_`banner`_`<br />● /getad?<br />● /getads?<br />● /getSponsor-<br />● /getSponsor.<br />● /getSponsor/`*`<br />● /getSponsor?<br />● /getSponsor`_`<br />● /getSponsors-<br />● /getSponsors.<br />● /getSponsors/`*`<br />● /getSponsors`_`<br />● /google`_`ads-<br />● /google`_`ads.<br />● /google`_`ads/`*`<br />● /google`_`ads?<br />● /google`_`afc-<br />● /google`_`afc/`*`<br />● /google`_`afc?<br />● /googlead?<br />● /googleadsense?<br />● /iframeAd-<br />● /iframeAd/`*`<br />● /iframeAd?<br />● /iframeAd`_`<br />● /image/ad?<br />● /image/ads.<br />● /image/ads/`*`<br />● /image/ads?<br />● /image/banner.$third-party<br />● /image/banner?$third-party<br />● /images/ad?<br />● /images/ads.<br />● /images/ads/`*`<br />● /images/ads?<br />● /images/banner-$third-party<br />● /images/banner.$third-party<br />● /images/banner?$third-party<br />● /images/banner`_`$third-party<br />● /images/banners-$third-party<br />● /images/banners.$third-party<br />● /images/banners?$third-party<br />● /images/banners`_`$third-party<br />● /img/ad?<br />● /img/ads.<br />● /img/ads/`*`<br />● /img/ads?<br />● /img/banner.$third-party<br />● /img/banner?$third-party<br />● /imgs/ad?<br />● /imgs/ads.<br />● /imgs/ads/`*`<br />● /imgs/ads?<br />● /imgs/banner?$third-party<br />● /intellitxt-<br />● /intellitxt.<br />● /intellitxt?<br />● /intellitxt`_`<br />● /jlisting-<br />● /jlisting.<br />● /jlisting?<br />● /jlisting`_`<br />● /js/ad-<br />● /js/ad.<br />● /js/ad?<br />● /js/ad`_`<br />● /js/banner-<br />● /js/banner?<br />● /js/banner`_`<br />● /js/omni-<br />● /js/omni.<br />● /js/omni/`*`<br />● /js/omni?<br />● /kokoku-<br />● /kokoku.<br />● /kokoku/`*`<br />● /kokoku?<br />● /kokoku`_`<br />● /koukoku-<br />● /koukoku.<br />● /koukoku?<br />● /koukoku`_`<br />● /live`_`ad?<br />● /LiveAds?<br />● /logimg-<br />● /logimg/`*`<br />● /logimg?<br />● /logimg`_`<br />● /metrics?<br />● /omni-$script<br />● /omni.$script<br />● /omni?$script<br />● /omni`_`$script<br />● /omniture?<br />● /openx?<br />● /overture?<br />● /pagead-<br />● /pagead.<br />● /pagead?<br />● /pagead`_`<br />● /payclick-<br />● /payclick.<br />● /payclick?<br />● /payclick`_`<br />● /popunder?<br />● /popunder2?<br />● /popup/promotion-<br />● /popup/promotion.<br />● /popup/promotion/`*`<br />● /popup/promotion?<br />● /pr`_`ad-<br />● /pr`_`ad.<br />● /pr`_`ad?<br />● /pr`_`ad`_`<br />● /pr`_`img-<br />● /pr`_`img.<br />● /pr`_`img?<br />● /pr`_`img`_`<br />● /promo?<br />● /promos/random-<br />● /promos/random.<br />● /promos/random/`*`<br />● /promos/random?<br />● /promotion?<br />● /quantcast-<br />● /quantcast/`*`<br />● /quantcast?<br />● /quantcast`_`<br />● /r.poptracking? -> .poptracking?<br />● /random`_`banner-<br />● /random`_`banner.<br />● /random`_`banner?<br />● /random`_`banner`_`<br />● /right-ad.<br />● /right-ad/`*`<br />● /right-ad?<br />● /right-ad`_`<br />● /show`_`ad-<br />● /show`_`ad/`*`<br />● /show`_`ad?<br />● /show`_`ad`_`<br />● /show`_`ads-<br />● /show`_`ads/`*`<br />● /show`_`ads?<br />● /show`_`ads`_`<br />● /showads-<br />● /showads/`*`<br />● /showads?<br />● /showads`_`<br />● /side`_`ad-<br />● /side`_`ad/`*`<br />● /side`_`ad?<br />● /side`_`ad`_`<br />● /side`_`ads-<br />● /side`_`ads/`*`<br />● /side`_`ads?<br />● /side`_`ads`_`<br />● /sponsor?<br />● /sponsors?<br />● /text`_`ad?<br />● /text`_`ads-<br />● /text`_`ads.<br />● /text`_`ads/`*`<br />● /text`_`ads?<br />● /text`_`ads`_`<br />● /textad-<br />● /textad/`*`<br />● /textad?<br />● /textad`_`<br />● /textads-<br />● /textads.<br />● /textads/`*`<br />● /textads?<br />● /textads`_`<br />● /trustclick-<br />● /trustclick/`*`<br />● /trustclick?<br />● /trustclick`_`<br />● /txt`_`ad?<br />● /txt`_`ads-<br />● /txt`_`ads.<br />● /txt`_`ads/`*`<br />● /txt`_`ads?<br />● /txt`_`ads`_`<br />● /urchin?<br />● /webtrends?<br />● `_`ad`_`statistics?<br />● `_`AdPlugin?<br />● `_`ads?<br />● `_`beacon?<br />● `_`google`_`afc?<br />● `_`iframeBanner-<br />● `_`iframeBanner.<br />● `_`iframeBanner/`*`<br />● `_`iframeBanner?<br />● `_`metrics?<br />● `_`omniture?<br />● `_`overture?<br />● `_`showad-<br />● `_`showad.<br />● `_`showad/<br />● `_`showad?<br />● `_`showad`_`<br />● `_`showads-<br />● `_`showads/<br />● `_`showads?<br />● `_`showads`_`<br />● `_`sponsor/<br />● `_`sponsor?<br />● `_`sponsor`_`|
|2011-10-27            |バナー広告を非表示（Hide banner ADs.）<br />● nicovideo.jp###banner|
|2011-10-27            |ムービープレーヤー上にあるニコアプリへのリンクをブロック（Block NICO-NICO-APPLICATIONS links in the movie player.）<br />● `|``|`res.nimg.jp/swf/appli/|
|2011-10-26            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`pref.okayama.jp/chiji/kocho/bn/|
|2011-10-26            |プロモーション広告を非表示（Hide promotions.）<br />● ##.promos|
|2011-10-26            |conduit.com の 1x1 画像を使ったサードパーティトラッキング生成スクリプトをブロック（Block third-party 1x1 image tracking generators produced by conduit.com .）<br />● `|``|`conduit-banners.com`^`|
|2011-10-26            |phalanx.co.jp のサードパーティのアフィリエイト広告をブロック（Block third-party affiliate ADs produced by phalanx.co.jp .）<br />● `|``|`ad-link.jp`^`$third-party|
|2011-10-25            |ヘッダーのコメントを [1.3.11a.3192 の変更](https://adblockplus.org/devbuilds/adblockplus/adblockplus-1.3.11a.3192.changelog.xhtml) に合わせた（Update header comment prefix for [1.3.11a.3192 update](https://adblockplus.org/devbuilds/adblockplus/adblockplus-1.3.11a.3192.changelog.xhtml).）<br />● ! URL: -> ! Homepage: |
|2011-10-25            |alexametrics.com のサードパーティ 1x1 画像生成スクリプトをブロック（Block third-party 1x1 image generators for tracking by alexametrics.com .）<br />● /atrk.$third-party|
|2011-10-25            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`babelzilla.org`^``*`/powerfox-|
|2011-10-24            |OpenX サーバーをブロック（Block an OpenX server, ref http://d.hatena.ne.jp/dullneko/20111024/p1. Thanx to @dullneko .）<br />● `|``|`iicdn.com`^`|
|2011-10-24            |Google Analytics の追加スクリプトをブロック（Block google analytics additional scripts.）<br />● /ga`_`social`_`tracking.$script|
|2011-10-24            |アクセス解析生成スクリプトをブロック（Block third-party analytics generators, reported via Issue Report.）<br />● /ad-navi/ga/`*`|
|2011-10-24            |MITSUE-LINKS のトラッキングをブロック（Block trackings by MITSUE-LINKS.）<br />● /matc.$script|
|2011-10-24            |広告を非表示（Hide ADs.）<br />● ###adArea|
|2011-10-24            |1x1 画像を使ったアクセス解析をブロック（Block analytics using 1x1 images.）<br />● /delivery/impression?|
|2011-10-24            |広告をブロック（Block ADs.）<br />● /delivery/?zoneid=|
|2011-10-24            |（Fixed false positive at user AD pages and added whitelist, reported via Issue Report. Thanx!.）<br />● `|``|`api.uad.nicovideo.jp`^` -> `|``|`api.uad.nicovideo.jp`^`$domain=~uad.nicovideo.jp<br />● @@`|``|`uad.nicovideo.jp/assets/$domain=uad.nicovideo.jp<br />● @@`|``|`uad.nicovideo.jp`^`$elemhide|
|2011-10-24            |scorecardresearch.com や analytics.ku6.com に通じるアクセス解析とビーコンの生成スクリプトを（Block analytics and beacon generators leading to scorecardresearch.com and analytics.ku6.com .）<br />● `|``|`ku6cdn.com/pv/|
|2011-10-24            |アクセス解析をブロック（Block analytics.）<br />● `|``|`analytics.ku6.com`^`|
|2011-10-24            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`allyes.com`^`$third-party|
|2011-10-24            |サードパーティの広告、トラッキング、ビーコンの生成スクリプトとそのアクセス先をブロック（Block third-party AD, tracking and beacon generators, and its generated destination.）<br />● `|``|`snyu.com`^`$third-party<br />● `|``|`aa.sdo.com`^`<br />● `|``|`aagw.sdo.com`^`<br />● `|``|`ipic.staticsdo.com`^`|
|2011-10-24            |[悪名高い1](http://google.com/safebrowsing/diagnostic?site=jino.ru) [悪名高い2](http://www.siteadvisor.com/sites/jino.ru) サードパーティ利用されるドメインをブロック（Block a [notorious1](http://google.com/safebrowsing/diagnostic?site=jino.ru) [notorious2](http://www.siteadvisor.com/sites/jino.ru) third-party domain.）<br />● `|``|`jino.ru`^`$third-party|
|2011-10-24            |PR リンクを非表示（Hide PR links.）<br />● diamond.jp###article-sptopics|
|2011-10-24            |ブログヘッダーとポストとの間にあるリンクを非表示（Hide links between blog header and posts.）<br />● blogos.com,news.livedoor.com###nav-theme|
|2011-10-24            |静的な PR リンクを非表示（Hide static PR links.）<br />● afpbb.com###bpnDirectoryBlock<br />● afpbb.com###prLinkBlock|
|2011-10-23            |ムービー上に表示されるクリック可能オーバーレイ領域をパラノイドフィルタ購読でブロック（Block movie clickable overlay with paranoid subscription.）<br />● `|``|`youtube.com/annotations/|
|2011-10-23            |接続断が発生するフィルタをコメントアウト（Commented out to avoid closing connection.）<br />● `|``|`ow.live.nicovideo.jp`^` -> ! `|``|`ow.live.nicovideo.jp`^`|
|2011-10-23            |不具合報告のあった問題を回避するため微調整（Adjusted to avoid false positives, reported via Issue Report.）<br />● `|``|`uad.nicovideo.jp`^` -> `|``|`api.uad.nicovideo.jp`^`|
|2011-10-23            |広告をブロック（Block ADs.）<br />● /getSponsors?|
|2011-10-23            |「なぞり検索」をブロック（Block selected-text search popups named NAZORI KENSAKU.）<br />● `|``|`livedoor.com/js/selectionSearch.$script|
|2011-10-23            |バナー広告を非表示（Hide banner ADs.）<br />● yahoo.co.jp###yregad|
|2011-10-23            |ブログヘッダーとポストとの間にあるリンクを非表示（Hide generated links and ADs between blog header and posts.）<br />● matomate.blog133.fc2.com###topArea<br />● matomate.blog133.fc2.com###topHeadline|
|2011-10-23            |リンク生成スクリプトをブロック（Block link generators.）<br />● /rssblogroll.<br />● /blogroll.|
|2011-10-23            |パスを修正（Fixed path.）<br />● `|``|`shinobi.jp`^``*`/tadaima/ -> `|``|`shinobi.jp/tadaima/|
|2011-10-22            |PR 広告をブロック（Block PR json requests.）<br />● `|``|`r.tabelog.com/contents/index?|
|2011-10-22            |不具合を避けるため、例外ドメインを追加（Adjusted to avoid false positives reported via Issue Report.）<br />● yahoo.co.jp##`*`[class`^`="ad"]:not([class`^`="add"]) -> ~used.realestate.yahoo.co.jp,yahoo.co.jp##`*`[class`^`="ad"]:not([class`^`="add"])|
|2011-10-22            |PR 広告を非表示（Hide PR ADs.）<br />● yahoo.co.jp###mainpr|
|2011-10-22            |プロモーション広告をブロック（Block promoting ADs.）<br />● /promotion-<br />● /promotion.<br />● /promotion/`*`<br />● /promotion`_`|
|2011-10-22            |市場広告をブロック（Hide Ichiba ADs with paranoid subscription.）<br />● nicovideo.jp###ichiba|
|2011-10-22            |広告を非表示（Hide ADs.）<br />● ###footerAd|
|2011-10-22            |死活確認をブロック（Block sending heart beat.）<br />● `|``|`ow.live.nicovideo.jp`^`|
|2011-10-22            |Urchen Tracking Module をブロック（Block Urchen Tracking Module.）<br />● `|``|`urc.live.nicovideo.jp`^`|
|2011-10-21            |[悪名高い](http://www.mywot.com/en/scorecard/goodsbrowser.com) ポップアップ広告のパーツ配信元をブロック（Block [notorious](http://www.mywot.com/en/scorecard/goodsbrowser.com) third-party parts of popup landing pages.）<br />● `|``|`goodsbrowser.com`^`|
|2011-10-21            |[悪名高い](http://www.mywot.com/en/scorecard/mgid.com) ポップアップ広告ランディングページをブロック（Block [notorious](http://www.mywot.com/en/scorecard/mgid.com) pupup landing pages.）<br />● `|``|`mgid.com`^`$third-party -> `|``|`mgid.com`^`$popup|
|2011-10-21            |ポップアップ広告生成元ページをブロック（Block popup source pages.）<br />● `*`$popup,image,~image,domain=bitshare.com`|`freakshare.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com -> `*`$popup,image,~image,domain=bitshare.com`|`filesonic.jp`|`freakshare.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com|
|2011-10-21            |[悪名高い1](http://www.mywot.com/en/scorecard/linkbucks.com) [悪名高い2](http://www.siteadvisor.com/sites/linkbucks.com/msgpage) ポップアップとその生成元スクリプトをブロック（Block [notorious1](http://www.mywot.com/en/scorecard/linkbucks.com) [notorious2](http://www.siteadvisor.com/sites/linkbucks.com/msgpage) third-party popups and its scripts.）<br />● `|``|`linkbucks.com`^`$popup,image,~image<br />● `|``|`linkbucks.com`^`$third-party|
|2011-10-21            |パラノイドフィルタ購読に移し、統合した（Moved to paranoid and merged with other filters.）<br />● /live`_`204? -> `_`204?<br />● /player`_`204? -> `_`204?<br />● /gen`_`204$domain=~maps.google.co.jp`|`~maps.google.com -> `_`204?<br />● /generate`_`204 -> `_`204?|
|2011-10-21            |204 を返すリクエストをパラノイドフィルタ購読でブロック（Block requests with parameters, which result in 204 No Content response.）<br />● /live`_`204?<br />● /player`_`204?|
|2011-10-21            |広告をブロック（Block ADs.）<br />● `|``|`uad.nicovideo.jp`^`|
|2011-10-21            |マーキーのリニューアルに対応しパラノイドフィルタ購読にフィルタを追加した [動画、生放送上部のマーキーエリアがリニューアル！‐ニコニコインフォ](http://blog.nicovideo.jp/niconews/2011/10/017623.html)（Block new marquees with paranoid subscription.）<br />● `|``|`nimg.jp/swf/player/marqueeplayer.|
|2011-10-19            |サードパーティのポップアップ広告ランディングページをブロック（Block a third-party popup landing domain.）<br />● `|``|`dailyvideorewards.com`^`$popup|
|2011-10-19            |PR 広告を非表示（Hide PRs.）<br />● tabelog.com###targeting`_`restaurants|
|2011-10-18            |バナー広告を非表示（Hide banner ADs.）<br />● ##.footerBanner<br />● ##.sideBanner|
|2011-10-18            |広告を非表示（Hide ADs.）<br />● nicovideo.jp##.sidewallAd|
|2011-10-18            |フィルタを１つに統合（Merged into one filter.）<br />● `|``|`livejasmin.com`^`$third-party -> `|``|`livejasmin.com`^`$popup<br />● `|``|`livejasmin.com/freechat/ -> `|``|`livejasmin.com`^`$popup<br />● `|``|`livejasmin.com/iframes/`_``_``_`ljlad/ -> `|``|`livejasmin.com`^`$popup<br />● `|``|`creatives.livejasmin.com`^`$popup -> `|``|`livejasmin.com`^`$popup|
|2011-10-18            |広告を非表示（Hide ADs.）<br />● h-online.com##.teaser`_`priceinsight|
|2011-10-18            |1x1 画像などのアクセス解析をブロック（Block analytics using 1x1 images.）<br />● /wtbase.$script<br />● /wtinit.$script|
|2011-10-18            |サードパーティのポップアップ広告ランディングページをブロック（Block third-party popup landing domain.）<br />● `|``|`azjmp.com`^`$popup<br />● `|``|`bandoo.com`^`$popup|
|2011-10-18            |パスを修正（Fixed path.）<br />● `|``|`virusbuster.jp`^``*`/trial`*``_`pop`_`$popup,image,~image -> `|``|`virusbuster.jp`^`$popup,image,~image|
|2011-10-17            |出来の悪いインラインスクリプトが原因で発生するレイアウト崩れをホワイトリスト追加で対処（Added to the whitelist to avoid layout collapse.）<br />● @@`|``|`fc2.com`^``*`/kanasoku/advertisement.js|
|2011-10-17            |jp.techcrunch.com で発生する ooyala.com の埋めこまれた動画プレーヤーが動かない問題をホワイトリストに追加することで回避（Added to the whitelist to avoid false positives with ooyala.com embeded movie player at jp.techcrunch.com .）<br />● @@//player.ooyala.com`^`|
|2011-10-17            |ちょっと粗削りなフィルタを削除（Eliminated a problematic filter.）<br />● ~~`|``|`ooyala.com$third-party~~|
|2011-10-17            |サードパーティ広告をブロック（Block third-party ADs.）<br />● /ads-$third-party|
|2011-10-17            |ロギングをブロック（Blcok logging .）<br />● `|``|`l.player.ooyala.com`^`|
|2011-10-17            |サードパーティで atwola.com へのトラッキングをブロック（Block third-party trackings leading to atwola.com .）<br />● `|``|`aolcdn.com/js/mg1.$script|
|2011-10-17            |AOL Advertising の広告ドメインとオブジェクトをブロック（Block AD damain and objects used by AOL Advertising.）<br />● `|``|`lightningcast.<br />● /lightningcast-|
|2011-10-17            |jp.techcrunch.com で ooyala.com の動画プレーヤーが再生できない不具合を回避するためコメントアウト（Commented out to avoid false positives with ooyala.com embeded movie player at jp.techcrunch.com .）<br />● `|``|`edgefcs.net`^` -> ! `|``|`edgefcs.net`^`|
|2011-10-17            |広告をブロック（Block ADs.）<br />● /ad`_`top`_`<br />● /ad`_`bottom`_`|
|2011-10-17            |ヘッダーのバナー広告をブロック（Block header banner ADs.）<br />● /kanasoku/9-|
|2011-10-17            |サードパーティのリンク生成スクリプトをブロック（Block third-party link generators.）<br />● `|``|`kanasoku`*`.coreserver.jp`^`$third-party|
|2011-10-17            |広告と混じった連結ファイルが広告判定される不具合を回避（Added whitelist to avoid false positives caused with combining files including ADs, reported via Issue Report.）<br />● @@`|``|`rottentomatoescdn.com/assets/`*`/ads.|
|2011-10-17            |不具合レポートで報告された freakshare.com をポップアップ広告の発生源のドメインに追加（Added freakshare.com as one of popup AD source domains, reported via Issue Report.）<br />● `*`$popup,image,~image,domain=bitshare.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com -> `*`$popup,image,~image,domain=bitshare.com`|`freakshare.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com|
|2011-10-17            |ロギングをブロック（Block logging.）<br />● `|``|`veoh.com/webplayed.<br />● `|``|`veoh.com/?cmd=|
|2011-10-17            |リダイレクトドメインになったのでオプションを削除（Minor adjustment because the domain scanscout.com is now redirected to tremorvideo.com .）<br />● `|``|`scanscout.com`^`$third-party -> `|``|`scanscout.com`^`|
|2011-10-17            |peer39.com の別名ドメインを使った yieldmanager.com やトラッキングのスクリプトをブロック（Block third-party AD generators leading to yieldmanager.com, and trackings, using an alias domain of peer39.com .）<br />● `|``|`peer39.net`^`|
|2011-10-17            |quantserve.com、bluekai.com、exelator.com、peer39.net、パラメータ付き 1x1 画像 をリクエストする tremorvideo.com の別名ドメインをブロック （Block third-party Video AD generators leading to quantserve.com, bluekai.com, exelator.com and peer39.net, 1x1 images with parameters, and its alias domain by tremorvideo.com .）<br />● `|``|`tremormedia.com`^`|
|2011-10-17            |antventure.com の iframe 広告などを含むサードパーティ動画リンク生成スクリプトをブロック（Block third-party video link generators with ADs like iframs of antventure.com, by Taboola.com .）<br />● `|``|`taboolasyndication.com`^`|
|2011-10-17            |アクセス解析をブロック（Block analytics.）<br />● `|``|`lstat.youku.com`^`|
|2011-10-17            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`atm.youku.com`^`|
|2011-10-17            |オーバーレイ広告をブロック（Block overlay ADs.）<br />● `|``|`youku.com`^``*`/js/popup.|
|2011-10-15            |[悪名高い1](http://google.com/safebrowsing/diagnostic?site=vkontakte.ru) [悪名高い2](http://google.com/safebrowsing/diagnostic?site=vk.com) [悪名高い3](http://www.mywot.com/en/scorecard/vkontakte.ru) [悪名高い4](http://www.mywot.com/en/scorecard/vk.com) [悪名高い5](http://www.siteadvisor.com/sites/vkontakte.ru/msgpage) [悪名高い6](http://www.siteadvisor.com/sites/vk.com/msgpage) サードパーティの SNS をブロック（Block [notorious1](http://google.com/safebrowsing/diagnostic?site=vkontakte.ru) [notorious2](http://google.com/safebrowsing/diagnostic?site=vk.com) [notorious3](http://www.mywot.com/en/scorecard/vkontakte.ru) [notorious4](http://www.mywot.com/en/scorecard/vk.com) [notorious5](http://www.siteadvisor.com/sites/vkontakte.ru/msgpage) [notorious6](http://www.siteadvisor.com/sites/vk.com/msgpage) third-party SNS.）<br />● `|``|`vkontakte.ru`^`$third-party<br />● `|``|`vk.com`^`$third-party|
|2011-10-15            |サードパーティのアフィリエイト広告をブロック（Block third-party affiliate ADs.）<br />● `|``|`ad1.ru`^`$third-party|
|2011-10-15            |[悪名高い](http://www.mywot.com/en/scorecard/fotostrana.ru) サードパーティのデートサイト広告をブロック（Block [notorious](http://www.mywot.com/en/scorecard/fotostrana.ru) third-party dating ADs.）<br />● `|``|`fotostrana.ru`^`$third-party|
|2011-10-15            |[悪名高い](http://www.mywot.com/en/scorecard/2leep.com) サードパーティ広告をブロック（Block [notorious](http://www.mywot.com/en/scorecard/2leep.com) third-party ADs.）<br />● `|``|`2leep.com`^`$third-party|
|2011-10-15            |名称が原因の不具合を避けるため、ホワイトリストに追加（Added to the whitelist to avoid a false positive with its name, reported via Issue Report.）<br />● @@`|``|`addons.mozilla.org/`*`/addon/adframe/$xmlhttprequest|
|2011-10-15            |media6degrees.com への 0x0 画像を使ったトラッキングを含むサードパーティのリンク生成スクリプトをブロック（Block third-party link generators including 0x0 image tracking generator by media6degrees.com .）<br />● `|``|`linkwithin.com`^`$third-party|
|2011-10-14            |1x1 画像ビーコンをブロック（Block 1x1 image beacons, reported via Issue Report.）<br />● `|``|`np7beacon.cloudapp.net`^`|
|2011-10-14            |ランダムバナースクリプトをブロック（Block banner randomization scripts.）<br />● `|``|`47news.jp/js/randam`_`|
|2011-10-14            |汎用フィルタ化したときに重複削除したフィルタを復活させた。当時の汎用フィルタがパラノイドに移ったため（Restore removed filters.）<br />● `|``|`log.china.cn`^`<br />● `|``|`log.chosunjns.com`^`<br />● `|``|`log.ekitan.com`^`<br />● `|``|`stats.bbc.co.uk`^`<br />● `|``|`stats.justin.tv`^`<br />● `|``|`stats.wordpress.com`^`<br />● `|``|`track.47news.jp`^`<br />● `|``|`track.hatena.ne.jp`^`<br />● `|``|`track.nifty.com`^`<br />● `|``|`tracking.fathomseo.com`^`<br />● `|``|`tracking.to`^`|
|2011-10-13            |サードパーティのリファラー解析をブロック（Block third-party referrer analytics with 0x0 images, reported via Issue Report.）<br />● `|``|`site-plan.jp`^`$third-party|
|2011-10-12            |bodyclick.net のエイリアスドメインを使ったサードパーティ広告をブロック。恐らく teasernet.com または teasernet.ru と同一グループ（Block third-party ADs using alias domain bodyclick.net, probably group of teasernet.com or teasernet.ru.）<br />● `|``|`tizer7.net`^`<br />● `|``|`tizer8.net`^`|
|2011-10-12            |ヘッダーのバナー広告をブロック（Hide header banner ADs.）<br />● newsweekjapan.jp###bnrHead|
|2011-10-11            |http://www.youtube.com/oracle の不具合が（自然）解消したのでホワイトリストをコメントアウトし旧来のフィルタを復活させた（Commented out whotelists and restore an eliminated filter because false positives at http://www.youtube.com/oracle no longer exist 2011-10-11.）<br />● @@`|``|`conviva.com/lpconfig/cfg/ -> ! @@`|``|`conviva.com/lpconfig/cfg/<br />●  @@`|``|`conviva.com/crossdomain.xml -> !  @@`|``|`conviva.com/crossdomain.xml<br />● `|``|`conviva.com`^`$third-party|
|2011-10-11            |iframe 広告を非表示（Hide iframe ADs.）<br />● yahoo.co.jp###LREC<br />● yahoo.co.jp###MON|
|2011-10-11            |PR を非表示（Hide PRs.）<br />● yahoo.co.jp###homeLRECAds<br />● yahoo.co.jp###homeLcsAdsBox<br />● yahoo.co.jp##.jprskyad<br />● yahoo.co.jp##.lbad|
|2011-10-10            |携帯アプリを勧めるプロンプトバードを非表示（Hide a promptbird saying that Get the Twitter app for your Android, Blackberry, iPhone, iPad, or Windows Phone 7.）<br />● twitter.com##.promptbird|
|2011-10-09            |不具合を避けるため、ドメイン例外を追加（Added a domain exception to avoid false positives.）<br />● -ads. -> -ads.$domain=~retweet-ads.net|
|2011-10-09            |サードパーティ広告をブロック（Block third-party ADs.）<br />● /payclick/`*`<br />● `|``|`profitwizard.net`^`<br />● `|``|`c8.net.ua`^`$third-party|
|2011-10-09            |/adv`_` と重複するフィルタを削除（Eliminated a duplicated filter with /adv`_`.）<br />● ~~/adv`_`out.~~|
|2011-10-09            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`autocentre.ua`^`$third-party<br />● `|``|`xwell.ru`^`|
|2011-10-09            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`s3.ua`^`|
|2011-10-09            |サードパーティの 1x1 画像を使ったトラッキングをブロック（Block third-party 1x1 tracking images.）<br />● `|``|`i.ua`^`$third-party|
|2011-10-09            |サードパーティの iframe 広告をブロック（Blcok third-party iframe ADs.）<br />● `|``|`admoon.net`^`$third-party|
|2011-10-09            |サードパーティのトラッキング生成スクリプトをブロック（BLock third-party tracking generators.）<br />● `|``|`bs.yandex.ru`^`|
|2011-10-09            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`metrika.yandex.ru`^`$third-party|
|2011-10-09            |Java を使ったサードパーティのライブチャットをブロック。ドメイン名ではなく IP アドレスを使うのでパスを使ってブロック（Block third-party live chat scripts using Java, which are distributed via IPs insted of domain names, somehow.）<br />● /DigiChat/`*`$third-party|
|2011-10-09            |teasernet.com や teasernet.ru の"Nacknet Investments Corp"グループをブロック（Block third-party AD tracking and analytics generators, group of "Nacknet Investments Corp" using domain teasernet.com or teasernet.ru .）<br />● /`_`search.js`|`$third-party<br />● `|``|`24smile.org`^`<br />● `|``|`campeut.com`^`<br />● `|``|`st00.net`^`|
|2011-10-09            |0x0 画像を使ったトラッキングを含む iframe をブロック（Block iframe ADs with 0x0 image trackers.）<br />● `|``|`boxz.cools4u.com`^`<br />● /adlayer.|
|2011-10-09            |サードパーティのライブチャットを\*パラノイド\*フィルタ購読でブロック（Block third-party Live Chat wiht the **paranoid** subscription.）<br />● `|``|`providesupport.com`^`$third-party|
|2011-10-09            |[悪名高い1](http://safeweb.norton.com/report/show?url=doook.com) [悪名高い2](http://www.browserdefender.com/site/doook.com/)サードパーティのスクリプトをブロック（Block a [notorious1](http://safeweb.norton.com/report/show?url=doook.com) [notorious2](http://www.browserdefender.com/site/doook.com/) domain distributing third-party scripts.）<br />● `|``|`doook.com`^`|
|2011-10-09            |カバー範囲を広げた（Adjusted to gain more coverage.）<br />● `_`ads.htm -> `_`ads.<br />● `_`ads-<br />● `_`ads/<br />● `_`ads`_`|
|2011-10-09            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`fivecool.tv`^`|
|2011-10-07            |PR 文字広告を非表示（Hide PR text.）<br />● yahoo.co.jp###clrEx|
|2011-10-07            |Facebook Connect を\*パラノイド\*フィルタ購読でブロック（Block Facebook Connect with **paranoid** subscription.）<br />● `|``|`connect.facebook.com`^`$domain=~facebook.com -> `|``|`connect.facebook.com`^`<br />● `|``|`connect.facebook.net`^`$domain=~facebook.com -> `|``|`connect.facebook.net`^`|
|2011-10-07            |ポップアップ広告ランディングページのオブジェクトをブロック（Block popup landing page objects.）<br />● `|``|`virusbuster.jp`^``*`/trial/|
|2011-10-07            |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`wapolabs.com/revplat/|
|2011-10-07            |広告をブロック（Block ADs.）<br />● -ads-<br />● -ads/<br />● -ads`_`|
|2011-10-07            |微調整（Minor adjustment.）<br />● -ads.ca.$script -> -ads.|
|2011-10-07            |scorecardresearch.com に通じるトラッキングをブロック（Block trackings leading to scorecardresearch.com .）<br />● /comscore-<br />● /comscore.<br />● /comscore/`*`<br />● /comscore`_`<br />● `|``|`washingtonpost.com`^``*`/site`_`traffic/|
|2011-10-07            |PV アップのためのりローダーをブロック（Block page reloader used only to increase PVs.）<br />● `|``|`washingtonpost.com`^``*`/homepagessi/|
|2011-10-07            |微調整（Minor adjustment.）<br />● `|``|`washingtonpost.com`^``*`/ad/$script -> `|``|`washingtonpost.com`^``*`/ad/<br />● `|``|`washingtonpost.com`^``*`/otto/$script -> `|``|`washingtonpost.com`^``*`/otto/|
|2011-10-07            |Omniture の A/B テストをブロック（Block Omniture A/B testing.）<br />● `|``|`washingtonpost.com`^``*`/otto/$script|
|2011-10-07            |広告をブロック（Block ADs.）<br />● `|``|`washingtonpost.com`^``*`/ad/$script|
|2011-10-07            |連結したスクリプトとスタイルシートは不具合の原因になりやすいので、ホワイトリストに追加（Merged whitelist used for combining scripts and stylesheets.）<br />● @@`|``|`wpdigital.net/wpost/css/combo? -> @@/combo?$script,stylesheet<br />● @@`|``|`yimg.com`^``*`/combo? -> @@/combo?$script,stylesheet|
|2011-10-07            |Omniture SiteCatalyst をブロック（Block Omniture SiteCatalyst.）<br />● `_`omniture-<br />● `_`omniture.<br />● `_`omniture/<br />● `_`omniture`_`|
|2011-10-07            |連結したスタイルシートでの不具合をホワイトリスト追加で回避（Added to the whitelist to avoid false positives with combined stylesheets.）<br />● @@`|``|`wpdigital.net/wpost/css/combo?|
|2011-10-07            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`adcash.com`^`$third-party|
|2011-10-07            |ポップアップ広告ランディングページをブロック（Block third-party popup AD landing pages.）<br />● `|``|`aeriagames.com`^`$popup|
|2011-10-07            |[悪名高い](http://www.websecurityguard.com/detail.aspx?domain=blinkosplash.com&url=blinkosplash.com)サードパーティ広告ドメインをブロック（Block a [notorious](http://www.websecurityguard.com/detail.aspx?domain=blinkosplash.com&url=blinkosplash.com) third-party AD domain.）<br />● `|``|`blinkosplash.com`^`|
|2011-10-06            |ポップアップ広告呼び出しスクリプトをブロック（Block a popup script caller.）<br />● `|``|`depositfiles.com/js/gold`_`offer.$script|
|2011-10-06            |ホワイトリストを追加して http://www.youtube.com/oracle での不具合を回避（Fixed the problem at http://www.youtube.com/oracle with newly added whitelists.）<br />● ! `|``|`livepass.conviva.com`^` -> `|``|`livepass.conviva.com`^`<br />● @@conviva.com/crossdomain.xml<br />● @@conviva.com/lpconfig/cfg/|
|2011-10-05            |ポップアップ広告ランディングページをブロック（Block third-party popup landing pages.）<br />● `|``|`888.com`^`$popup|
|2011-10-05            |広告をブロック（Block ADs.）<br />● /ad`_`agency/`*`<br />● `_`ad`_`agency`_`<br />● `_`adagency/<br />● /adshow?<br />● /ad?loc=|
|2011-10-05            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`banner.lardi-trans.com`^`<br />● `|``|`adcreative.hangame.co.jp`^`|
|2011-10-05            |強力な SEO で google 検索結果上位に表示される検索結果を非表示（Hide annoying search result out of search result because of too strong SEO.）<br />● encrypted.google.com,www.google.com,www.google.co.jp##a[href`*`="//ceron.jp/"]|
|2011-10-04            |アフィリエイト広告を非表示（Hide affiliate AD links.）<br />● ##a[href`*`="?AFFILIATE="]<br />● ##a[href`*`="?affiliate="]|
|2011-10-04            |kukuru.yahoo.co.jp でも不具合を避けるため、ドメイン例外を追加（Added domain exceptions to avoid false positives at kukuru.yahoo.co.jp, reported by **@dullneko** .）<br />● ~id.dwmail.jp,~login.mail.goo.ne.jp###ad -> ~id.dwmail.jp,~login.mail.goo.ne.jp,~kukuru.yahoo.co.jp###ad<br />● ~video.fc2.com##`*`[id`*`="`_`ad`_`"]:not(body):not(input):not([id`*`="no`_`ad"]) -> ~video.fc2.com,~kukuru.yahoo.co.jp##`*`[id`*`="`_`ad`_`"]:not(body):not(input):not([id`*`="no`_`ad"])|
|2011-10-04            |[悪名高い1](http://google.com/safebrowsing/diagnostic?site=kuaiche.com) [悪名高い2](http://www.siteadvisor.com/sites/kuaiche.com) [悪名高い3](http://www.mywot.com/en/scorecard/kuaiche.com)サードパーティの広告生成スクリプトをブロック（Block [notorious1](http://google.com/safebrowsing/diagnostic?site=kuaiche.com) [notorious2](http://www.siteadvisor.com/sites/kuaiche.com) [notorious3](http://www.mywot.com/en/scorecard/kuaiche.com) third-party AD scripts.）<br />● `|``|`kuaiche.com`^`|
|2011-10-04            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`ousns.com`^`|
|2011-10-04            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`woniu666.com`^`$third-party<br />● `|``|`alimama.cn`^`$third-party|
|2011-10-04            |bitshare.com, isohunt.com, megavideo.com, torrentbox.com をポップアップ広告を発動するドメインとして追加（Added bitshare.com, isohunt.com, megavideo.com, torrentbox.com to popup source domains.）<br />● `*`$popup,image,~image,domain=megaupload.com -> `*`$popup,image,~image,domain=bitshare.com`|`isohunt.com`|`megaupload.com`|`megavideo.com`|`torrentbox.com|
|2011-10-04            |誤作動を避けるため、ホワイトリストを\*パラノイド\*フィルタ購読に追加（Added to the whitelist in the **paranoid** subscription.）<br />● @@`|``|`ameba.jp/blog/ucs/js/editor/popups/|
|2011-10-04            |微調整（Minor adjustment.）<br />● `|``|`virusbuster.jp`^``*`trial/sem/$popup -> `|``|`virusbuster.jp`^``*`/trial`*``_`pop`_`$popup,image,~image|
|2011-10-04            |megaupload.com のポップアップウィンドウ広告をブロック（Block popup window ADs at megaupload.com .）<br />● `*`$popup,image,~image,domain=megaupload.com|
|2011-10-04            |[バージョン 1.3.11a.3162 以降に実装](https://adblockplus.org/development-builds/experimental-pop-up-blocking-support)されている実験的なポップアップのブロックオプションを追加（Added new experimental option "popup" to block window popups.）<br />● `|``|`eurogrand.com`^` -> `|``|`eurogrand.com`^`$popup<br />● `|``|`ezwebcam.com`^` -> `|``|`ezwebcam.com`^`$popup<br />● `|``|`ilivid.com`^` -> `|``|`ilivid.com`^`$popup<br />● `|``|`creatives.livejasmin.com`^` -> `|``|`creatives.livejasmin.com`^`$popup<br />● `|``|`mobileraffles.com`^` -> `|``|`mobileraffles.com`^`$popup<br />● `|``|`partypoker.com`^` -> `|``|`partypoker.com`^`$popup<br />● `|``|`travian.jp`^` -> `|``|`travian.jp`^`$popup<br />● `|``|`virusbuster.jp`^``*`trial/sem/ -> `|``|`virusbuster.jp`^``*`trial/sem/$popup<br />● `|``|`williamhill.com`^` -> `|``|`williamhill.com`^`$popup|
|2011-10-03            |微調整（Minor adjustment.）<br />● /ads.$script,image -> /ads.|
|2011-10-03            |http://www.youtube.com/oracle で発生する不具合を避けるため、コメントアウト（Commented out to avoid false positive at http://www.youtube.com/oracle, reported by **@dullneko** .）<br />● `|``|`conviva.com`^`$third-party -> ! `|``|`livepass.conviva.com`^`|
|2011-10-03            |**パラノイド\*フィルタ購読でトラッキングをブロック（Block tracking with the**paranoid**subscription.）**<br />● ?log=|
|2011-10-03            |広告を非表示（Hide ADs.）<br />● ###AD1<br />● ###AD2<br />● ###AD3<br />● ###AD4<br />● ###AD5<br />● ###AD6<br />● ###AD7<br />● ###AD8<br />● ###AD9<br />● ###ad3<br />● ###ad4<br />● ###ad5<br />● ###ad6<br />● ###ad7<br />● ###ad8<br />● ###ad9<br />● ##.AD1<br />● ##.AD2<br />● ##.AD3<br />● ##.AD4<br />● ##.AD5<br />● ##.AD6<br />● ##.AD7<br />● ##.AD8<br />● ##.AD9<br />● ##.ad1<br />● ##.ad2<br />● ##.ad3<br />● ##.ad4<br />● ##.ad5<br />● ##.ad6<br />● ##.ad7<br />● ##.ad8<br />● ##.ad9|
|2011-10-03            |広告をブロック（Block ADs.）<br />● .adInfo.|
|2011-10-03            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`nhncorp.jp`^`$third-party|
|2011-10-03            |teasernet.com または teasernet.ru の別名ドメインでサードパーティの広告とトラッキングをブロック（Block a third-party AD and tracking domain - an alias of teasernet.com or teasernet.ru .）<br />● `|``|`daccroi.com`^`|
|2011-10-03            |サードパーティの iframe 広告生成スクリプトをブロック（Block third-party iframe AD genetators.）<br />● `|``|`negolist.com`^`$third-party|
|2011-10-03            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`kolition.com`^`|
|2011-10-03            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`internet-yadro.com`^`$third-party|
|2011-10-03            |livepass.conviva.com と一緒に使われるサードパーティのトラッキングをブロック（Block third-party trackings used with livepass.conviva.com .）<br />● `|``|`lphbs.com`^`|
|2011-10-02            |不具合を避けるため、**パラノイド\*フィルタ購読のホワイトリストに追加（Added to the whitelist in the**paranoid**subscription to avoid false positives, reported via Issue Report, investigated by**@dullneko**.）**<br />● @@`|``|`evernote.com`^``*`/Logger.|
|2011-10-02            |広告をブロック（Block ADs.）<br />● `|``|`ad2.<br />● `|``|`ad3.|
|2011-10-02            |不具合を避けるため、**パラノイド\*フィルタ購読に移動（Moved to the**paranoid**subscription to avoid false positives.）**<br />● /logger-<br />● /logger.<br />● /logger/`*`<br />● /logger`_`|
|2011-10-02            |アクセス解析付き CTA 広告をブロック（Block Call To Action ADs with analytics.）<br />● `|``|`slidesharecdn.com`^``*`/proCtaBox.|
|2011-10-02            |テキスト広告を非表示（Hide text ADs, investigated by **@bot`_`collector**.）<br />● mixi.jp###contentMatch|
|2011-10-02            |パラメータ付き画像を使ったサードパーティのトラッキングをブロック（Block third-party tracking using images with parameters.）<br />● `|``|`trackfeed.com`^`$third-party|
|2011-10-01            |不具合を避けるため、**パラノイド\*フィルタ購読へ追加（Added to the whitelist in the**paranoid**subscription to avoid false positives.）**<br />● @@`|``|`mixi.jp`^``*`/popup|
|2011-10-01            |**パラノイド\*フィルタ購読へ移した（Moved to the**paranoid**subscription.）**<br />● /popup.$script|
|2011-10-01            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● /google`_`analytics.|
|2011-10-01            |サードパーティのバナー広告もしくは 1x1 画像をブロック（Block third-party banner ADs or 1x1 image beacons.）<br />● `|``|`tenso.com`^`$third-party|
|2011-10-01            |ポップアップ広告のランディングページにあるオブジェクトをブロック（Block popup AD landing page objects.）<br />● `|``|`partypoker.com`^`|
|2011-10-01            |不具合を避けるため、**パラノイド\*フィルタ購読に移動（Moved to the**paranoid**subscription to avoid frequent false positives.）**<br />● @@/jquery.form.track.changes.$script<br />● @@`|``|`amazon.`*`/shiptrack/<br />● @@`|``|`clustrmaps.com/stats/$first-party<br />● @@`|``|`data.jma.go.jp`^``*`/stats<br />● @@`|``|`tbs.co.jp`^``*``_`stats.$stylesheet<br />● &tracking=$third-party<br />● -stats-<br />● -stats.<br />● -stats/<br />● -stats`_`<br />● -track-<br />● -track.<br />● -track/<br />● -track`_`<br />● -tracker-<br />● -tracker.<br />● -tracker/<br />● -tracker`_`<br />● -tracking-<br />● -tracking.<br />● -tracking/<br />● -tracking`_`<br />● .stats-<br />● .stats.<br />● .stats/<br />● .stats`_`<br />● .track-<br />● .track.<br />● .track/<br />● .track`_`<br />● .tracker-$domain=~tracker-software.com<br />● .tracker.<br />● .tracker/<br />● .tracker`_`<br />● .tracking-<br />● .tracking.<br />● .tracking/<br />● .tracking`_`<br />● /`_`tracker.<br />● /stats-<br />● /stats.<br />● /stats/`*`<br />● /stats?<br />● /stats`_`<br />● /track-<br />● /track.<br />● /track/`*`<br />● /track`_`<br />● /tracker-<br />● /tracker.$domain=~dominos.com<br />● /trackers.<br />● /tracker/`*`$domain=~dominos.com<br />● /tracker`_`<br />● /trackers/`*`<br />● /tracking-<br />● /tracking.<br />● /tracking/`*`<br />● /tracking`_`<br />● ?tracking=$third-party<br />● `_`stats-<br />● `_`stats.<br />● `_`stats/<br />● `_`stats`_`<br />● `_`track-<br />● `_`track.<br />● `_`track/<br />● ! False positives at iGoogle are reported via Issue Reports.）<br />● 2011-09-07<br />● `_`track`_`$domain=~gmodules.com`|`~google.com`|`~google.co.jp<br />● `_`tracker-<br />● `_`tracker.$domain=~google.com`|`~google.co.jp<br />● `_`tracker/<br />● `_`tracker`_`<br />● `_`tracking-<br />● `_`tracking.<br />● `_`tracking/<br />● `_`tracking`_`<br />● `|``|`log.<br />● `|``|`pixel.<br />● `|``|`stats.<br />● `|``|`statistics.<br />● `|``|`track.<br />● `|``|`tracker.<br />● `|``|`tracking.|
|2011-09-30            |akamai.net 配信に対応（Added an variant in case of use with akamai.net .）<br />● .impact-ad.jp/rc/|
|2011-09-30            |rakulog.com を使用せずに IP アドレスで代用する Adblock Plus 回避策に対応（Added an alias filter of `|``|`rakulog.com`^`$third-party because IP address is used instead of domain name.）<br />● /rakulog.$script|
|2011-09-30            |サードパーティの GeoLocation スクリプトをブロック（Block third-party geolocation scripts.）<br />● `|``|`docodoco.jp`^`$third-party<br />● /docodoco?|
|2011-09-30            |トラッキングをブロック（Block trackings.）<br />● /trackers.|
|2011-09-30            |広告リクエストをブロック（Block AD requests.）<br />● `|``|`hyperion.gawker.com`^`|
|2011-09-30            |GeoLocation をブロック（Block geolocation detectors.）<br />● /at.js.$script|
|2011-09-30            |広告をブロック（Block ADs.）<br />● &file=ads&<br />● ?file=ads&<br />● =advertisement&<br />● /adparts-<br />● /adparts.<br />● /adparts/`*`<br />● /adparts`_`<br />● /adPlayer-<br />● /adPlayer/`*`<br />● /adPlayer`_`|
|2011-09-30            |サードパーティのパフォーマンス測定用スクリプトをブロック（Block third-party metrics http://stevesouders.com/episodes/ .）<br />● /eum/rum.$script<br />● /eum/rum-$script|
|2011-09-30            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`inedomedia.com`^`$third-party|
|2011-09-30            |サードパーティのチャットを\*パラノイドフィルタ購読\*でブロック（Block third-party livechat with the **paranoid** subscription.）<br />● `|``|`olark.com`^`$third-party<br />● `|``|`rakuchat.jp`^`$third-party|
|2011-09-29            |グーグル広告を非表示（Hide google ADs.）<br />● ###googleAds<br />● ##.googleAds|
|2011-09-29            |グーグル広告をブロック（Block google ADs.）<br />● /google-ads`_`|
|2011-09-29            |サードパーティでサイズが０の画像をブロック（Block third-party logging images whose Content-Length is 0.）<br />● `|``|`l.popin.cc`^`|
|2011-09-29            |ポップアップ広告ランディングページのオブジェクトをブロック（Block popup AD landing page objects.）<br />● `|``|`williamhill.com`^`<br />● `|``|`ezwebcam.com`^`|
|2011-09-29            |誤作動しているフィルタを削除（Eliminated a false positive filter.）<br />● `|``|`rakuten.co.jp/content/top-ajax/trans.$image|
|2011-09-29            |プロモート動画を非表示（Hide promoted movies.）<br />● youtube.com##.watch-pyv-vid|
|2011-09-28            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`iida.jp`^``*`blogparts/|
|2011-09-28            |サードパーティの 1x1 画像ビーコン生成スクリプトをブロック（Block third-party 1x1 image beacon generators.）<br />● `|``|`newswatch.co.jp`^`$third-party|
|2011-09-27            |（Block analytics using 1x1 images, produced by activecore.jp, reported by **@dullneko** via Issue Report.）<br />● /`_`a`_`cast.$script<br />● /ad`_`insight/`*`|
|2011-09-27            |1x1 画像とクッキーを使ったアクセス解析をブロック（Block analytics using 1x1 images and cookies.）<br />● `|``|`activecore.jp`^`$third-party<br />● `|``|`actracer.daiwahouse.co.jp`^`|
|2011-09-27            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`nielsen.com`^`$third-party|
|2011-09-27            |1x1 Flash を含む [悪名高い](http://www.mywot.com/en/scorecard/acs86.com) ドメインブロック（Block third-party [notorilus](http://www.mywot.com/en/scorecard/acs86.com) domain including 1x1 flash.）<br />● `|``|`acs86.com`^`|
|2011-09-27            |ポップアップ広告ランディングページのオブジェクトをブロック（Block popup AD landing page objects.）<br />● `|``|`mobileraffles.com`^`<br />● `|``|`ilivid.com`^`<br />● `|``|`travian.jp`^`|
|2011-09-27            |conduit.com の別名ドメインを\*パラノイド\*フィルタ購読でブロック（Block an alias domain of conduit.com to the **paranoid** subscription.）<br />● `|``|`conduit-banners.com`^`|
|2011-09-27            |トラッキングもしくはアクセス解析をブロック（Block tracking or analytics.）<br />● /logger-<br />● /logger.<br />● /logger/`*`<br />● /logger`_`|
|2011-09-27            |キャンペーンバナー広告をブロック（Block campaign banners.）<br />● `|``|`rakuten.co.jp/camp/|
|2011-09-27            |s\_code の派生型を\*パラノイド\*フィルタ購読でブロック（Block valiants of s`_`code with the **paranoid** subscription.）<br />● /s`_`code2.$script<br />● /s`_`code2/`*`$script<br />● /s`_`code2`_`$script<br />● `_`s`_`code2.$script<br />● `_`s`_`code2/$script<br />● `_`s`_`code2`_`$script|
|2011-09-27            |楽天のショップへ誘導するプロモーション広告をブロック（Block promoting ADs leading to Rakuten shops.）<br />● `|``|`etool.rakuten.co.jp`^`|
|2011-09-27            |プロモーション広告をブロック（Block promoting ADs.）<br />● /promo-<br />● /promo.<br />● /promo/`*`<br />● /promo`_`|
|2011-09-27            |微調整（Minor adjustment.）<br />● /is`_`sc`_` -> /is`_`sc`_`$script|
|2011-09-27            |アクセス解析をブロック（Block analytics.）<br />● /is`_`sc`_`$script<br />● `|``|`rakuten.co.jp/common00/|
|2011-09-27            |1x1 画像を使ったトラッキングスクリプトとその画像をブロック（Block a tracking generator and 1x1 images themselves.）<br />● `|``|`infoseek.co.jp/ajax/js/ashiato-$script<br />● `|``|`rakuten.co.jp/com/img/home/t.$image<br />● `|``|`rakuten.co.jp/content/top-ajax/trans.$image|
|2011-09-26            |サードパーティのアフィリエイト広告をブロック（Block third-party affiliate ADs.）<br />● `|``|`v2cigs.com`^`$third-party|
|2011-09-26            |1x1 画像を使ったアクセス解析をブロック（Block third-party analytics using 1x1 images.）<br />● `|``|`whoson.com`^`$third-party|
|2011-09-26            |誤作動を避けるため、ホワイトリストに追加（Added to the whitelist to avoid false positives reported via Issue Report.）<br />● @@`|``|`amazon.`*`/shiptrack/|
|2011-09-26            |誤作動を避けるため、微調整（Adjusted to avoid false positives.）<br />● .adsense- -> .adsense-$domain=~google.com|
|2011-09-26            |**パラノイド\*フィルタ購読でアクセス解析またはトラッキングをブロック（Block analytics or trackings with the**paranoid**subscription.）**<br />● /logger.|
|2011-09-26            |1x1 画像を使ったアクセス解析スクリプトをブロック（Block analytics generators using 1x1 images.）<br />● `|``|`tbs.co.jp/rtac/|
|2011-09-26            |x-log.jp のサードパーティ・アクセス解析をブロック（Block third-party analytics produced by x-log.jp, reported via Issue Report.）<br />● `|``|`log-marketing.jp`^`|
|2011-09-26            |writeup.co.jp のサードパーティ・アクセス解析をブロック（Block third-party analytics produced by writeup.co.jp, reported via Issue Report.）<br />● `|``|`clickanalyzer.jp`^`$third-party|
|2011-09-26            |（Workaround for adblock detector, which includes "adblock = false;" only.）<br />● @@`|``|`static.isohunt.com/js/adframe.$script|
|2011-09-26            |広告をブロック（Block ADs.）<br />● /adx.<br />● /iframeAd.|
|2011-09-26            |1x1 画像ビーコン等の meebo スクリプトをブロック（Block meebo scripts including 1x1 beacon images for example.）<br />● /meebo.$script|
|2011-09-26            |ポップアップ広告のランディングページのオブジェクトをブロック（Block popup AD landing pages.）<br />● `|``|`eurogrand.com`^`$third-party -> `|``|`eurogrand.com`^`|
|2011-09-26            |サードパーティの iframe を使ったトラッキングをブロック（Block third-party iframe trackings.）<br />● `|``|`sis.amazon.com`^`<br />● `|``|`amazon-cornerstone.com`^`|
|2011-09-26            |サードパーティの見えない iframe ビーコンをブロック（Block third-party invisible iframe beacons.）<br />● `|``|`endless.com`^`$third-party|
|2011-09-26            |**@dullneko** 指摘のフィルタが正規表現になってしまっている書き間違いを修正（Fixed the regular expression filter reported by **@dullneko**.）<br />● /omni/$script -> /omni/`*`$script|
|2011-09-25            |不具合レポートで報告のあった広告を非表示（Hide ADs, reported via Issue Report.）<br />● ###adPRtext<br />● ###sideRecommend<br />● ##.adPRtext<br />● ##.sideRecommend<br />● ##a[href`*`="/advertising/"]<br />● ##a[href`*`="&partnerId="]|
|2011-09-25            |トラッキング付きのバナー広告をブロック（Block banner ADs with tracking.）<br />● `|``|`bnx.me`^`$third-party|
|2011-09-25            |トラッキングもしくはアクセス解析をブロック（Block tracking or analytics.）<br />● /blog`_`ppv/`*`|
|2011-09-25            |analyzer2 などのサーバー名にも対応するため調整（Adjusted to cover various server names like analyzer2, used for iframe analytics.）<br />● `|``|`analyzer.dtiblog.com`^` -> `|``|`analyzer`*`.dtiblog.com`^`|
|2011-09-25            |カウンターをブロック（Block counters.）<br />● /hist`_`count.$~image|
|2011-09-25            |短すぎ警告が出るが有用なフィルタを復活（Coming back too short filter which is still useful.）<br />● ! /pr`_`ad/`*` -> /pr`_`ad/`*`|
|2011-09-25            |不具合の多いフィルタを\*パラノイド\*に移動（Moved to a little bit problematic filters to the **paranoid**.）<br />● @@`|``|`anime.biglobe.ne.jp`^``*`log.$object<br />● @@`|``|`anime.biglobe.ne.jp`^``*`log`_`$image<br />● @@`|``|`jp-bank-card.jp/common/jpb`_`imgs/jc`_`log`_`$image<br />● @@`|``|`sci.la.coocan.jp`^``*`/log/<br />● -log-<br />● -log.$domain=~twilog.org`|`~y-log.net<br />● -log/<br />● -log`_`<br />● .log-<br />● .log.<br />● .log/<br />● .log`_`<br />● /log-$domain=~comodo.com<br />● /log.<br />● /log/`*`<br />● /log`_`<br />● `_`log-<br />● `_`log.<br />● `_`log/<br />● `_`log`_`|
|2011-09-24            |誤作動を避けるため、ホワイトリストに追加（Added to the whitelist to avoid false positives.）<br />● @@`|``|`data.jma.go.jp`^``*`/stats|
|2011-09-24            |広告生成スクリプトをブロック（Block an AD generator.）<br />● `|``|`imgchili.com`^``*`/showa.$script|
|2011-09-24            |crowdscience.com, technoratimedia.com, adnxs.com, atdmt.com, quantserve.com, adadvisor.net, scorecardresearch.com, openx.net, admeld.com へリクエストするサードパーティの iframe 広告をブロック。このドメインは openx.org の別名ドメインでもある（Block a third-party iframe AD domain including crowdscience.com, technoratimedia.com, adnxs.com, atdmt.com, quantserve.com, adadvisor.net, scorecardresearch.com, openx.net, admeld.com . This is one of alias domains of openx.org .）<br />● `|``|`mediadakine.com`^`|
|2011-09-24            |psmk2.net 同様に xbox-news.com で JavaScript 有効時で広告をブロックしたときに発生するレイアウト崩れを回避するため、ホワイトリストに追加（Added to the whitelist to avoid intentional false positives at xbox-news.com. They occor when javascript is enabled and AD scripts are blocked.）<br />● @@`|``|`xbox-news.com/data/js/adbg.$script<br />● @@`|``|`gyoen.minpos.com/delivery/ajs.php?zoneid=79&|
|2011-09-23            |livejasmin.com、streamate.com へのオーバーレイ＋ポップアップ広告をブロック（Block overlay and popup ADs leading to livejasmin.com and streamate.com .）<br />● `|``|`imagedunk.com/hiokax`_`|
|2011-09-23            |scorecardresearch.com、truste.com、betrad.com へのリクエストを生成するサードパーティの広告スクリプトをブロック（Block third-party AD trackings generators leading to scorecardresearch.com, truste.com and betrad.com .）<br />● `|``|`adxpose.com`^`$third-party|
|2011-09-23            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`evidon.com`^`<br />● `|``|`truste.com`^`$third-party<br />● `|``|`compete.com`^`$third-party|
|2011-09-23            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`mofos.com`^`$third-party|
|2011-09-23            |広告をブロック（Block ADs.）<br />● &adSpace=<br />● &iad=|
|2011-09-23            |「iGoogle でガジェットが表示されない」というクレームを減らすため、ドメイン例外を追加（Adjusted to reduce complaints reported via Issue Report, investigated by **@dullneko** and **@tofukko** .）<br />● `_`track`_`$domain=~google.com`|`~google.co.jp -> `_`track`_`$domain=~gmodules.com`|`~google.com`|`~google.co.jp|
|2011-09-22            |bodyclick.net の別名ドメインを使ったサードパーティのアフィリエイト広告をブロック（Block a third-party affiliate ADs using an alias domain of bodyclick.net .）<br />● `|``|`tizer6.net`^`|
|2011-09-22            |サードパーティの [悪名高い](http://google.com/safebrowsing/diagnostic?site=mycounter.ua) トラッキング付きカウンターをブロック。カウンターには画像を使うべき（Block third-party [notorious](http://google.com/safebrowsing/diagnostic?site=mycounter.ua) counter scripts with trackings. Counters should use images only.）<br />● `|``|`mycounter.ua`^`$third-party|
|2011-09-22            |類似ドメインを統合（Merged domains.）<br />● `|``|`dosugcz.in`^` -> `|``|`dosugcz.<br />● `|``|`dosugcz.biz`^` -> `|``|`dosugcz.|
|2011-09-22            |サードパーティの iframe 広告をブロック（Block third-party porno iframe ADs.）<br />● `|``|`dosugcz.biz`^`|
|2011-09-22            |ポップアップ広告をブロック（Block popups.）<br />● /popup.$script<br />● `|``|`r1fclick.com`^`|
|2011-09-22            |更に多くの誤作動を避けるため、ホワイトリストを調整（Adjusted to avoid more false positives.）<br />● @@`|``|`anime.biglobe.ne.jp`^``*`feedback`_`log`_`$image -> @@`|``|`anime.biglobe.ne.jp`^``*`log`_`$image<br />● @@`|``|`anime.biglobe.ne.jp`^``*`log.$object|
|2011-09-21            |frame での誤作動を避けるため、ホワイトリストに追加（Added to the whitelist to avoid false positives with frames, reported via Issue Report.）<br />● @@`|``|`sci.la.coocan.jp`^``*`/log/|
|2011-09-21            |広告とアクセス解析をブロック（Block ADs and analytics.）<br />● .adsense-<br />● .analytics-|
|2011-09-21            |OpenX を使った広告をブロック（Block OpenX ADs.）<br />● /lg.php?bannerid=<br />● /fc.php?script=|
|2011-09-20            |広告をブロック（Block ADs.）<br />● `|``|`displayads.|
|2011-09-20            |誤作動を避けるため、フィルタ対象を画像に限定（Added option to limit the filter only for images to avoid a false with openlayers.org librarys used at jma.go.jp, reported via Issue Report.）<br />● /pixel.$domain=~pcgameshardware.de -> /pixel.$image,domain=~pcgameshardware.de|
|2011-09-20            |誤作動を避けるため微調整（Adjusted to avoid false positives.）<br />● `|``|`fc2.com/pv.$image -> `|``|`fc2.com/pv.$image|
|2011-09-20            |1x1 アクセス解析用画像をブロック（Block 1x1 images for analytics.）<br />● `|``|`fc2.com/ana/<br />● `|``|`fc2.com/ana2/<br />● /ana2/analyzer.<br />● /ana2/processor.|
|2011-09-19            |1x1 iframe やクッキーを使ったサードパーティのトラッキンぐをブロック（Block third-party ADs including 1x1 iframe tracking and cookie generators.）<br />● `|``|`cxense.com`^`$third-party|
|2011-09-19            |1x1 画像とクッキーを使ったアクセス解析／どラッキングをブロック（Block analytics and trackings by fc2.com, using 1x1 image and cookie.）<br />● /ana/analyzer.<br />● /ana/processor.|
|2011-09-19            |連結されたスクリプトをホワイトリストに追加（Added to the whitelist to avoid false positives with combined scripts.）<br />● @@`|``|`yimg.com`^``*`/combo/<br />● @@`|``|`yimg.com/zz/combo? -> @@`|``|`yimg.com`^``*`/combo?|
|2011-09-19            |誤作動を避けるため、ホワイトリストに追加（Added to the whitelist to avoid false positives displaying RSS titles, reported via Issue Report.）<br />● @@`|``|`nec.co.jp`^``*`/rss.$script|
|2011-09-19            |サードパーティの Omniture SiteCatalyst をブロック（Block third-party Omniture SiteCatalyst.）<br />● `_`s`_`code.$script<br />● `_`s`_`code/$script<br />● `_`s`_`code`_`$script<br />● /s`_`code. -> /s`_`code.$script<br />● /s`_`code/`*` -> /s`_`code/`*`$script|
|2011-09-19            |coremetrics.com によるサードパーティのアクセス解析をブロック（Block third-party analytics produced by coremetrics.com .）<br />● /coremetrics-<br />● /coremetrics.<br />● /coremetrics/`*`<br />● /coremetrics`_`|
|2011-09-19            |倫理的に問題のあるポップアップ広告ランディングページのオブジェクトをブロック（Block ethically problematic AD popup landing pages.）<br />● `|``|`virusbuster.jp`^``*`trial/sem/|
|2011-09-19            |babelzilla.org で ".track." が jQuery プラグインの "JQUERY FORM TRACK CHANGES" を誤検出する問題をホワイトリストに追加して対応（Added to the whitelist to avoid ".track." false positives with a jQuery Plugin named "JQUERY FORM TRACK CHANGES", at WTS in babelzilla.org .）<br />● @@/jquery.form.track.changes.$script|
|2011-09-19            |広告をブロック（Block ADs.）<br />● /openx-|
|2011-09-18            |広告を非表示（Hide ADs.）<br />● ###bottomAds<br />● ###bottomads|
|2011-09-18            |「見たログ登録」ボタン画像のファイル名「btn`_`feedback`_`log`_`off.gif」がフィルタ「`_`log`_`」にマッチしてブロックされてしまう不具合を修正（Fixed Adding to the whitelist to avoid false positives with "Seen Log Regist" buttons whose file name is "btn`_`feedback`_`log`_`off.gif" matching "`_`log`_`" filter at anime.biglobe.ne.jp, reported via Issue Report.）<br />● @@`|``|`anime.biglobe.ne.jp`^``*`feedback`_`log`_`$image|
|2011-09-18            |ドメイン例外からホワイトリストに移動（Moved a domain exception to the whitelist.）<br />● `_`log`_`$domain=~jp-bank-card.jp -> `_`log`_`<br />● @@`|``|`jp-bank-card.jp/common/jpb`_`imgs/jc`_`log`_`$image|
|2011-09-17            |リンク生成スクリプトをブロック（Block link generators.）<br />● /rss1.$script<br />● /rss2.$script<br />● /rss3.$script|
|2011-09-17            |サードパーティの広告をオーバーレイウィンドウ表示する iframe をブロック（Block third-party iframes with a overlaid AD window.）<br />● `|``|`novamov.com`^`$third-party|
|2011-09-17            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`anisen.tv`^`$third-party<br />● `|``|`anisen.biz`^`$third-party|
|2011-09-17            |サードパーティのランキング用 Flash 生成スクリプトをブロック（Block third-party ranking flash generators.）<br />● `|``|`with2.net`^`$third-party|
|2011-09-17            |アクセス解析をブロック（Block analytics.）<br />● `|``|`fc2.com/analyze.$script|
|2011-09-17            |リンク生成スクリプトをブロック（Block link generators.）<br />● /rss.$script|
|2011-09-17            |サードパーティの画像を使ったリファラートラッキングをブロック（Block third-party referrer trackings using a image.）<br />● `|``|`swcs.jp`^`$third-party|
|2011-09-17            |リンク生成スクリプトをブロック。ファイルが行方不明だけど…（Block link generators though the file does not exist right now.）<br />● /kanasoku/rss.|
|2011-09-17            |adspace.jp によるサードパーティの in-text 広告をブロック（Block third-party in-text ADs produced by adspace.jp .）<br />● `|``|`in-text.jp`^`|
|2011-09-17            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`agift-ad.com`^`$third-party|
|2011-09-17            |サードパーティのランキングバナーをブロック（Block third-party ranking banner.）<br />● `|``|`blogmura.com`^`$third-party|
|2011-09-17            |ブログヘッダーとエントリー間のスクリプト生成リンク集をブロック（Block link box between blog header and entry.）<br />● `|``|`netaatoz.jp/rss|
|2011-09-17            |微調整（Minor adjustment.）<br />● `|``|`creamu.com`*``^`rsswidget. -> `|``|`creamu.com`^``*`rsswidget.|
|2011-09-16            |ポップアンダー広告をブロック（Block popunder.）<br />● /popundr.|
|2011-09-16            |サードパーティのポルノ系 iframe 広告をブロック（Block third-party porno iframe ADs.）<br />● `|``|`girlsteachsex.com`^`$third-party<br />● `|``|`premiumhdv.com`^`$third-party|                   |
|2011-09-16            |saymedia.com による scorecardresearch.com、quantserve.com、bluekai.com へのリクエストを生成するサードパーティの広告生成スクリプトとビーコンをブロック（Block third-party AD generators and beacons leading to scorecardresearch.com, quantserve.com, bluekai.com, produced by saymedia.com .）<br />● `|``|`videoegg.com`^`|
|2011-09-16            |サードパーティの 1x1 画像とクッキーを使ったトラッキング生成スクリプトをブロック（Block third-party 1x1 image and cookie tracking generators.）<br />● `|``|`optify.net`^`$third-party|
|2011-09-16            |フィルタをシンプルに集約（Merged to a generic filter `|``|`beacon.search.yahoo.co -> `|``|`beacon.|
|2011-09-16            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`intergi.com`^`$third-party<br />● `|``|`lijit.com`^`$third-party|
|2011-09-16            |ブログヘッダーとエントリーの間に表示されるスクリプト生成リンクの詰まったボックスを非表示（Hide box filled with script-generated links between header and entrys.）<br />● kanasoku.blog82.fc2.com###headline<br />● kanasoku.blog82.fc2.com###twitter`_`rank<br />● kanasoku.blog82.fc2.com##.entry`_`parma > .entry`_`body|
|2011-09-16            |liveads.jp や accesstrade.net へのリンク生成スクリプトをブロック（Block link generators leading to liveads.jp or accesstrade.net .）<br />● /kanasoku/at`_`side.<br />● /kanasoku/Live.|
|2011-09-16            |広告をブロック（Block ADs.）<br />● /advertisement-<br />● /advertisement.<br />● /advertisement/`*`<br />● /advertisement`_`<br />● /live`_`ad-<br />● /live`_`ad/`*`<br />● /live`_`ad`_`<br />● /LiveAds-<br />● /LiveAds/`*`<br />● /LiveAds`_`|
|2011-09-16            |バナー広告をランダム表示するスクリプトをブロック。ついでに微調整（Block randomized banner AD generators in the blog header, and minor adjustment.）<br />● `|``|`fc2.com`^``*`/random.$script<br />● `|``|`fc2.com`^``*`janre.js -> `|``|`fc2.com`^``*`janre.$script|
|2011-09-16            |ブログヘッダーとエントリーの間に表示されるツイート数ランキング生成スクリプトをブロック（Block ranking generator of tweeted.）<br />● `|``|`kanasoku.`*`/thumb/|
|2011-09-15            |Issue Report で報告のあった不具合を否定条件を追加することで回避（Added a negative condition to avoid false positives, reported via Issue Report, investigated by **@factorymark** and **@kabipantu** .）<br />● ~video.fc2.com##`*`[id`*`="`_`ad`_`"]:not(body):not(input) -> ~video.fc2.com##`*`[id`*`="`_`ad`_`"]:not(body):not(input):not([id`*`="no`_`ad"])|
|2011-09-15            |Omniture をブロック（Block Omniture.）<br />● /omni/$script|
|2011-09-15            |広告をブロック（Block ADs.）<br />● /quantcast.|
|2011-09-15            |jp 以外のホスト名にも対応（Minor adjustment to cover other host names.）<br />● ##a[href`*`="jp.brothersoft.com"] -> ##a[href`*`=".brothersoft.com"]|
|2011-09-15            |Issue Report で報告のあったサードパーティのアクセス解析をブロック（Block third-party analytics, reported via Issue Report.）<br />● `|``|`pclicks.com`^`$third-party|
|2011-09-15            |Issue Report で報告のあったログイン画像が _log_ フィルタでブロックされる不具合を避けるためにドメイン例外を追加（Added domain exception to avoid false positives, reported via Issue Report.）<br />● `_`log`_` -> `_`log`_`$domain=~jp-bank-card.jp|
|2011-09-15            |Issue Report で報告のあったバナー広告をブロック（Block banner ADs, reported via Issue Report.）<br />● `|``|`sanyo.oni.co.jp/clients/|
|2011-09-15            |Issue Report で報告のあった PR 要素を非表示（Hide PR elements, reported via Issue Report.）<br />● ###prbox<br />● ##.prbox<br />● ##.prTxt|
|2011-09-14            |ブログヘッダーとエントリーの間に挿入されるスクリプト生成されたリンク集を非表示（Hide script-generated links over blog entry.）<br />● akb48matome.com##.akbantena|
|2011-09-14            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`vcm.jp`^`$third-party|
|2011-09-14            |サードパーティの広告パーツをブロック（Block third-party AD parts.）<br />● `|``|`shinobi.jp`^``*`/tadaima/|
|2011-09-14            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`caribbeancomgirl.com`^`$third-party|
|2011-09-14            |ブロック対象を柔軟にする為の微調整（Minor djustment to cover other host names.）<br />● `|``|`customize.dtiserv.com`^` -> `|``|`dtiserv.com`^`$third-party<br />● `|``|`affiliate.dtiserv.com`^` -> `|``|`dtiserv.com`^`$third-party|
|2011-09-14            |lavasoft.com の製品 Ad-Aware での不具合を修正（Fixed false positives with Ad-Aware at lavasoft.com, reported by **@dullneko** .）<br />● @@`|``|`lavasoft.com`^``*`/ad`_`aware/<br />● @@`|``|`lavasoft.com`^`$elemhide|
|2011-09-13            |virustotal.com での誤作動を避けるためホワイトリストに追加（Added to the whitelist to avoid false positives at virustotal.com .）<br />● @@`|``|`virustotal.hispasecsistemas.netdna-cdn.com`^``*`/analysis-|
|2011-09-13            |&affiliateid= パラメーター付き URL の為に動画ファイルが見れない不具合をホワイトリストに追加することで回避（Added to the whitelist to avoid false positives with movie files.）<br />● @@.mp4?`*`&affiliateid=|
|2011-09-13            |サードパーティの 1x1 アクセス解析画像をブロック（Block third-party 1x1 analytics images.）<br />● `|``|`brightcove.com/1pix.|
|2011-09-13            |https 用のドメイン secure.eloqua.com にも対応できるよう微調整（Adjusted to cover secure.eloqua.com for https.）<br />● `|``|`now.eloqua.com`^` -> `|``|`eloqua.com`^`$third-party|
|2011-09-13            |trackingsoft.com によるサードパーティの 1x1 トラッキング iframe をブロック（Block third-party 1x1 tracking iframes produced by trackingsoft.com .）<br />● `|``|`roia.biz`^`$third-party|
|2011-09-13            |サードパーティの広告ドメインとその別名ドメインもブロック（Block third-party AD domain and its alias.）<br />● `|``|`dedicatedmedia.com`^`$third-party<br />● `|``|`dedicatednetworks.com`^`$third-party|
|2011-09-13            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`steelhousemedia.com`^`$third-party|
|2011-09-13            |trackalyzer.com の 1x1 画像を用いたトラッキングをブロック（Block 1x1 image trackings of trackalyzer.com .）<br />● /trackalyze.$script|
|2011-09-13            |[悪名高い](http://www.mywot.com/en/scorecard/veruta.com) サードパーティの 0x0 iframe トラッキングをブロック（Block third-party [notorious](http://www.mywot.com/en/scorecard/veruta.com) 0x0 iframe trackings.）<br />● `|``|`veruta.com`^`$third-party|
|2011-09-13            |1x1 画像を用いたサードパーティのアクセス解析をブロック（Block third-party analytics using 1x1 images.）<br />● `|``|`traffiq.com`^`$third-party|
|2011-09-13            |アクセス解析及びトラッキングをブロック（Block analytics or tracking.）<br />● /stats?|
|2011-09-13            |サードパーティの lightbox 広告をブロック（Block third-party lightbox ADs.）<br />● `|``|`vsp-online.com`^`|
|2011-09-13            |広告をブロック（Block ADs.）<br />● ?advTile=<br />● &advTile=<br />● `|``|`adv.<br />● /adv-<br />● /adv.<br />● /adv/`*`<br />● /adv`_`<br />● &adsize=<br />● ?adsize=<br />● /ads?<br />● /ad?act=<br />● /ad.act?|
|2011-09-13            |サードパーティのポルノ系 iframe 広告をブロック（Block third-party porno iframe ADs.）<br />● `|``|`moviebox.com`^`$third-party<br />● `|``|`exgfnetwork.com`^`<br />● `|``|`adrocketmedia.com`^`<br />● `|``|`boyfriendtv.com`^`$third-party<br />● `|``|`flashmediaportal.com`^`|
|2011-09-12            |re.veritrans.co.jp へ通じるサードパーティのレコメンド生成スクリプトをブロック（Block third-party recommendation generators leading to re.veritrans.co.jp .）<br />● /sbi`_`recommend.$script|
|2011-09-12            |サードパーティのレコメンド広告生成スクリプトと 0x0 画像を使ったビーコンをブロック（Adjusted to block both third-party recommendation AD generators and 0x0 tracking beacon images.）<br />● `|``|`veritrans.co.jp/bcon/ -> `|``|`re.veritrans.co.jp`^`$third-party|
|2011-09-11            |1x1 画像を使ったタグ付けをブロック（Block 1x1 tracking image tags.）<br />● `|``|`dailymotion.com/sense/|
|2011-09-11            |サードパーティの iframe 広告生成スクリプトをブロック（Block third-party iframe AD generators.）<br />● `|``|`amalily.com`^`|
|2011-09-11            |箱型広告をブロック（Block box Ads.）<br />● /ad`_`box-<br />● /ad`_`box.<br />● /ad`_`box/`*`<br />● /ad`_`box`_`|
|2011-09-11            |サードパーティのアクセス解析 1x1 画像生成スクリプトをブロック（Block third-party 1x1 analytics image generators.）<br />● `|``|`mlstat.com`^`|
|2011-09-11            |スタイルシートを誤ってブロックしないようホワイトリストに追加（Added to the whitelist to avoid false positive with stylesheets like http://www.tbs.co.jp/radio/eb/shared/css/baseball`_`stats.css, reported by TAM via blog.）<br />● @@`|``|`tbs.co.jp`^``*``_`stats.$stylesheet|
|2011-09-10            |1x1 画像を引き伸ばし、アンカーのクリック範囲を広くする為だけに使っていたのでドメイン例外とした（Added a domain exception to avoid false positives.）<br />● /pixel. -> /pixel.$domain=~pcgameshardware.de|
|2011-09-10            |infonline.de によるサードパーティの 1x1 画像トラッキングをブロック（Block third-party 1x1 tracking images by infonline.de .）<br />● `|``|`ivwbox.de`^`|
|2011-09-10            |定期的に広告スプラッシュ画面へリダイレクトするスクリプトをブロック（Block splash opening page redirecting scripts.）<br />● `|``|`ismedia.jp`^``*`/welcome.$script<br />● `|``|`nikkeibp.co.jp`^``*`-welcome.$script<br />● `|``|`diamond.jp/common/js/welcome.$script -> `|``|`diamond.jp`^``*`/welcome.$script|
|2011-09-10            |mixi.jp の mreco.jp 別名ドメインをブロック（Block an alias domain of mreco.jp, used by mixi.jp.）<br />● `|``|`mreco0.jp`^`|
|2011-09-10            |アクセス解析をブロック（Block analytics.）<br />● /analysis-$third-party<br />● /analysis.$third-party<br />● /analysis/`*`$third-party<br />● /analysis`_`$third-party<br />● `|``|`analysis.$third-party|
|2011-09-10            |サードパーティのアクセス解析とトラッキング付きクーポン生成スクリプトをブロック（Block third-party coupon generators with analytics and tracking.）<br />● `|``|`dealply.com`^`$third-party|
|2011-09-10            |広告をブロック（Block ADs.）<br />● /side`_`ad.<br />● /side`_`ads.<br />● /ad/show?|
|2011-09-09            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`antevenio.com`^`$third-party|
|2011-09-09            |サードパーティの広告バナーと 1x1 画像トラッキングをブロック（Block third-party AD banner and 1x1 tracking images.）<br />● `|``|`alianzis.com`^`$third-party|
|2011-09-09            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`brucelead.com`^`|
|2011-09-09            |サードパーティの youtube フィッシング iframe をブロック（Block third-party youtube phishing iframes.）<br />● `|``|`videos-de-facebook.com`^`$third-party|
|2011-09-09            |サードパーティの広告ドメインとその別名ドメインもブロック（Block third-party AD domain and its alias .）<br />● `|``|`zanox.com`^`$third-party<br />● `|``|`zanox-affiliate.de`^`|
|2011-09-09            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`actinside.com`^`<br />● `|``|`metanetwork.com`^`$third-party|
|2011-09-09            |サードパーティのギャンブル系 iframe 広告をブロック（Block third-party gambling iframe ADs.）<br />● `|``|`todocasino.com`^`$third-party|
|2011-09-09            |広告サーバーをブロック（Block AD servers.）<br />● `|``|`phpadsnew.|
|2011-09-09            |誤作動を避けるため、ドメイン例外に y-log.net を追加（Added a domain exception to avoid false positives.）<br />● -log.$domain=~twilog.org -> -log.$domain=~twilog.org`|`~y-log.net|
|2011-09-08            |バナー広告をブロック。ついでに微調整（Block banner ADs and minor adjustments.）<br />● `|``|`babelzilla.org`^``*`-powerfox.<br />● `|``|`babelzilla.org/`*`/addonfox- -> `|``|`babelzilla.org`^``*`/addonfox-<br />● `|``|`babelzilla.org/`*`/addonfox`_` -> `|``|`babelzilla.org`^``*`/addonfox`_`|
|2011-09-08            |誤作動報告がなかなか収束しないので、フィルタ購読の更新間隔を 12 時間毎から 6 時間毎に短縮。確か about:config で extensions.adblockplus.synchronizationinterval の値も同等以下に設定する必要あり（Update Interval is changed from 12 to 6. Probably you have to change extensions.adblockplus.synchronizationinterval value at about:config|
|2011-09-08            |サードパーティの iframe 等の広告をブロック（Block third-party ADs including iframe.）<br />● `|``|`follolin.com`^`$third-party|
|2011-09-08            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`acnt.biz`^`$third-party|
|2011-09-07            |twilog.org のバナー広告を非表示（Hide AD banners.）<br />● twilog.org###uf + div + div|
|2011-09-07            |twilog.org での誤作動を避けるため、ドメイン例外を追加（Added a domain-restricting option to avoid false positives at twilog.org. ）<br />● -log. -> -log.$domain=~twilog.org|
|2011-09-07            |ファーストパーティの誤作動を避けるためドメイン例外を追加（Added to avoid false positives.）<br />● @@`|``|`clustrmaps.com/stats/$first-party|
|2011-09-07            |誤作動を避けるためドメイン例外を追加（Added a domain exception to avoid false positives, investigated by **@dullneko** .）<br />● .tracker- -> .tracker-$domain=~tracker-software.com<br />● `_`tracker. -> `_`tracker.$domain=~google.com`|`~google.co.jp|
|2011-09-07            |comodo での不具合を避けるためドメイン例外を追加（Added domain exception to avoid a false positive at comodo.com reported via Issue Report saying that a login button image is blocked.）<br />● /log- -> /log-$domain=~comodo.com|
|2011-09-07            |iGoogle での誤作動を避けるためドメイン例外を追加（Added domain exception to avoid false positives at iGoogle.）<br />● `_`track`_` -> `_`track`_`$domain=~google.com`|`~google.co.jp|
|2011-09-07            |stat は statistics を狙ったものだが、static の意だと誤作動するのでコメントアウトした（Commented out to avoid false positives over "static".）<br />● -stat- -> ! -stat-<br />● -stat. -> ! -stat.<br />● -stat/ -> ! -stat/<br />● -stat`_` -> ! -stat`_`<br />● .stat- -> ! .stat-<br />● .stat. -> ! .stat.<br />● .stat/ -> ! .stat/<br />● .stat`_` -> ! .stat`_`<br />● /stat- -> ! /stat-<br />● /stat.$domain=~ameblo.jp`|`~ameba.jp -> ! /stat.$domain=~ameblo.jp`|`~ameba.jp<br />● /stat/`*` -> ! /stat/`*`<br />● /stat`_` -> ! /stat`_`<br />● `_`stat- -> ! `_`stat-<br />● `_`stat. -> ! `_`stat.<br />● `_`stat/ -> ! `_`stat/<br />● `_`stat`_` -> ! `_`stat`_`<br />● `|``|`stat.$domain=~ameblo.jp`|`~ameba.jp -> ! `|``|`stat.$domain=~ameblo.jp`|`~ameba.jp|
|2011-09-07            |ameba.jp の不具合を修正（Added a domain exception to avoid false positives at ameba.jp reported via Issue Report.）<br />● /stat.$domain=~ameblo.jp -> /stat.$domain=~ameblo.jp`|`~ameba.jp<br />● `|``|`stat.$domain=~ameblo.jp -> `|``|`stat.$domain=~ameblo.jp`|`~ameba.jp|
|2011-09-06            |広告を非表示（hide ADs.）<br />● ##.sideAd<br />● ##.sideTxtAd|
|2011-09-06            |ドメイン例外を追加して **@jmeiro** 報告の不具合を回避（Added a domain option to avoid false positives reported by **@jmeiro** .）<br />● /stat. -> /stat.$domain=~ameblo.jp<br />● `|``|`stat. -> `|``|`stat.$domain=~ameblo.jp|
|2011-09-06            |誤作動を避けるためホワイトリストに追加（Added to the whitelist to avoid false positives.）<br />● @@`|``|`gstatic.com/analytics/|
|2011-09-06            |誤作動を避けるためサードパーティオプションを追加（Added third-party option to avoid massive false positives.）<br />● /analytics- -> /analytics-$third-party<br />● /analytics. -> /analytics.$third-party<br />● /analytics/`*` -> /analytics/`*`$third-party<br />● /analytics`_` -> /analytics`_`$third-party|
|2011-07-25            |アクセス解析機能と広告挿入機能付きのサードパーティ・ムービー・プレーヤーをブロック（Block third-party movie player with analytics and ADs.）<br />● `|``|`ooyala.com$third-party|
|2011-07-25            |d.yimg.com/mi/ywa.js, www.visitor-track.com/admin/loghit.asp?, google-analytics.com/ga.js へのリクエストを生成するサードパーティアクセス解析スクリプトをブロック（Block third-party analytics generators leading to d.yimg.com/mi/ywa.js, www.visitor-track.com/admin/loghit.asp?, google-analytics.com/ga.js .）<br />● `|``|`ensighten.com`^`$third-party|
|2011-07-25            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`percentmobile.com`^`$third-party<br />● `|``|`visitor-track.com`^`$third-party|
|2011-07-25            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`analytics.$third-party<br />● /ywa.$script<br />● `|``|`stratigent.com`^`$third-party|
|2011-07-25            |**パラノイドフィルタ購読** のドメイン例外が古くなってきたのでを一旦リセット（Reset obsolete domain exceptions to simplify filters in the **paranoid** subscription.）<br />● `|``|`google-analytics.com`^`$domain=~grammy.com`|`~web-cache.chocomaru.com -> `|``|`google-analytics.com`^`<br />● /s`_`code.$domain=~sonystyle.com -> /s`_`code.|
|2011-09-06            |不具合を避けるためドメイン例外を追加（Added domain exceptions to avoid false positives.）<br />● /tracker. -> /tracker.$domain=~dominos.com<br />● /tracker/`*` -> /tracker/`*`$domain=~dominos.com|
|2011-09-06            |1x1 画像をブロック（Added 1x1 pixel blockers.）<br />● `|``|`pixel.<br />● /pixel.$third-party -> /pixel.<br />● /pixel?$third-party -> /pixel?|
|2011-09-06            |通常フィルタ購読の DoNotTrack フィルタを削除（Eliminated a DoNotTrack filter in the normal subscription.）<br />● `*`$donottrack,image,~image|
|2011-09-06            |汎用ブロックフィルタを追加（Added more generic filters.）<br />● -log.<br />● -metrics.<br />● -stat.<br />● -stats.<br />● -track.<br />● -tracker.<br />● -tracking.<br />● /analytics-<br />● /analytics/`*`<br />● /analytics`_`<br />● /log.<br />● /metrics.<br />● /stat.<br />● `|``|`stats.<br />● /track.<br />● /tracker.<br />● -beacon.<br />● -beacon/<br />● -beacon`_`<br />● -beacons.<br />● -beacons/<br />● -beacons`_`<br />● -log-<br />● -log/`*`<br />● -log`_`<br />● -metrics-<br />● -metrics/<br />● -metrics`_`<br />● -stat-<br />● -stat.<br />● -stat/<br />● -stat`_`<br />● -stats-<br />● -stats.<br />● -stats/<br />● -stats`_`<br />● -track-<br />● -track.<br />● -track/<br />● -track`_`<br />● -tracker-<br />● -tracker.<br />● -tracker/<br />● -tracker`_`<br />● -tracking-<br />● -tracking.<br />● -tracking/<br />● -tracking`_`<br />● .log-<br />● .log.<br />● .log/<br />● .log`_`<br />● .metrics-<br />● .metrics.<br />● .metrics/<br />● .metrics`_`<br />● .stat-<br />● .stat.<br />● .stat/<br />● .stat`_`<br />● .stats-<br />● .stats.<br />● .stats/<br />● .stats`_`<br />● .track-<br />● .track.<br />● .track/<br />● .track`_`<br />● .tracker-<br />● .tracker.<br />● .tracker/<br />● .tracker`_`<br />● .tracking-<br />● .tracking.<br />● .tracking/<br />● .tracking`_`<br />● /log-<br />● /log/`*`<br />● /log`_`<br />● /metrics-<br />● /metrics/`*`<br />● /metrics`_`<br />● /stat-<br />● /stat/`*`<br />● /stat`_`<br />● /stats-<br />● /stats/`*`<br />● /stats`_`<br />● /track-<br />● /track/`*`<br />● /track`_`<br />● /tracker-<br />● /tracker`_`<br />● `_`log-<br />● `_`log.<br />● `_`log/<br />● `_`log`_`<br />● `_`metrics-<br />● `_`metrics.<br />● `_`metrics/<br />● `_`metrics`_`<br />● `_`stat-<br />● `_`stat.<br />● `_`stat/<br />● `_`stat`_`<br />● `_`stats-<br />● `_`stats.<br />● `_`stats/<br />● `_`stats`_`<br />● `_`track-<br />● `_`track.<br />● `_`track/<br />● `_`track`_`<br />● `_`tracker-<br />● `_`tracker.<br />● `_`tracker/<br />● `_`tracker`_`<br />● -utm.ca.$script -> -utm.$script<br />● /tracker/`*`$third-party -> /tracker/`*`<br />● /trackers/`*`$third-party -> /trackers/`*`<br />● /tracking-$third-party -> /tracking-<br />● /tracking.$third-party -> /tracking.<br />● /tracking/`*`$third-party -> /tracking/`*`<br />● /tracking`_`$third-party -> /tracking`_`<br />● `|``|`log.china.cn`^` `|``|`log.chosunjns.com`^` `|``|`log.ekitan.com`^` -> `|``|`log.<br />● `|``|`stats.$third-party `|``|`stats.bbc.co.uk`^` `|``|`stats.justin.tv`^` `|``|`stats.wordpress.com`^` -> `|``|`stats.<br />● `|``|`statistics.$third-party -> `|``|`statistics.<br />● `|``|`track.$third-party `|``|`track.47news.jp`^` `|``|`track.hatena.ne.jp`^` `|``|`track.nifty.com`^` -> `|``|`track.<br />● `|``|`tracker.$third-party -> `|``|`tracker.<br />● `|``|`tracking.$third-party `|``|`tracking.fathomseo.com`^` `|``|`tracking.to`^` -> `|``|`tracking.<br />● /logimg.$image -> /logimg.<br />● /log1.js -> /log1.<br />● /logimg.$image -> /logimg.|
|2011-09-05            |不具合レポートで指摘の 1x1 画像や cookie を使ったトラッキング生成スクリプトをブロック（Block 1x1 image and cookie tracking generators, reported via Issue Report.）<br />● `|``|`log.china.cn`^`|
|2011-09-05            |[悪名高い](http://www.siteadvisor.com/sites/online-metrix.net/msgpage) [悪名高い](http://www.mywot.com/en/scorecard/online-metrix.net) サードパーティの難読化されたスクリプトをブロック（Block third-party [notorious](http://www.siteadvisor.com/sites/online-metrix.net/msgpage) [notorious](http://www.mywot.com/en/scorecard/online-metrix.net) obfuscated JavaScripts.）<br />● `|``|`online-metrix.net`^`|
|2011-09-05            |iframe バナー広告をブロック（Block banner iframe ADs.）<br />● /banner`_`iframe.|
|2011-09-05            |ポップアンダーを含むサードパーティ広告をブロック（Block third-party ADs including popunder.）<br />● `|``|`heyos.com`^`$third-party|
|2011-09-05            |広告をブロック（Block ADs.）<br />● /adscores/`*`, &admeld`_`<br />● ?ad`_`size=<br />● =OXM`_`<br />● /delivery/afr.|
|2011-09-05            |iframe 広告をブロック（Block iframe ADs.）<br />● /ad/iframe/`*` /ad/iframes/`*`|
|2011-09-05            |サードパーティの画像内広告をブロック（Block third-party in-image ADs.）<br />● `|``|`gumgum.com`^`$third-party|
|2011-09-05            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`adotic.com`^`$third-party|
|2011-09-05            |不具合レポートで指摘の広告ヘッダーを非表示（Hide AD headers, reported via Issue Report.）<br />● hmv.co.jp##.tmplLogo<br />● l-tike.com###mhInner|
|2011-09-04            |2o7.net を含むアクセス解析スクリプト生成をブロック（Block analytics generators leading to 2o7.net .）<br />● /js/omni`_`|
|2011-09-04            |微調整（Minor adjustment.）<br />● /analytics.**$third-party** -> /analytics.<br />● /analytics?**$third-party** -> /analytics?<br />● /analyticsid.**$third-party** -> /analyticsid.|
|2011-09-03            |情報商材系のリンクを非表示（Hide links of information material business.）<br />● ##a[href`*`="infotop.jp/order."]|
|2011-09-03            |不具合レポートで指摘の plus.google.com 画面上部の div がクラス名 f-ad で誤作動している件を **@zirweed** に調査協力してもらい修正（Added negative condition to avoid false positive at plus.google.com, reported via Issue Report, investigation by **@zirweed** (thanx!).）<br />● ##`*`[class$="-ad"]:not(body):not(input):not([class`^`="a-"]) -> ##`*`[class$="-ad"]:not(body):not(input):not([class`^`="a-"])**:not([class`^`="f-"])**|
|2011-09-03            |不具合レポートで指摘の amazon.co.jp で商品コードと非表示フィルタが偶然マッチする問題を修正（Added domain exception to avoid false positives over product codes reported via Issue Report.）<br />● ##a[href`*`="-PR/"] -> **~amazon.co.jp**##a[href`*`="-PR/"]|
|2011-09-03            |1x1 画像トラッキングビーコンをブロック（Block 1x1 tracking image beacons.）<br />● /bcon.$third-party|
|2011-09-03            |更に多くのビーコンをブロック（Block more beacons.）<br />● `_`beacon-<br />● `_`beacon.<br />● `_`beacon/`*`<br />● `_`beacon`_`|
|2011-09-03            |hulu.jp で見つけた 1x1 画像や flash を使ったトラッキング・ロギングをブロック（Block 1x1 image, flash trackings, beacons, and loggings found around hulu.jp.）<br />● @@`|``|`hulu.`*`/site-player/<br />● /playertracking/`*`<br />● `_`beacon.<br />● `|``|`hulu.`*`/cram.<br />● `|``|`hulu.`*`/gc?<br />● `|``|`hulu.`*`/guid.<br />● `|``|`hulu.`*`/vc.<br />● `|``|`hulu.`*`/viewed/<br />● `|``|`t-ak.hulu.com`^`<br />● `|``|`t2.hulu.com`^`<br />● `|``|`huluim.com/images/`_`.$image<br />● `|``|`edgefcs.net`^`|
|2011-09-02            |サードパーティのアクセス解析ヒートマップをブロック（Block third-party analytics used for heat map.）<br />● `|``|`clickdensity.com`^`$third-party|
|2011-09-02            |トラッキング生成スクリプトをブロック（Block tracking generators.）<br />● /AutoTracker.$script|
|2011-09-02            |不具合レポートで報告された問題をホワイトリストに追加することで回避（Added to the whitelist to avoid false positive reported via Issue Report.）<br />● @@`|``|`researchmap.jp`^``*`/counter/$stylesheet|
|2011-09-02            |1x1 画像を使ったトラッキングをブロック（Block 1x1 image tracking generators.）<br />● `|``|`track.hatena.ne.jp`^`|
|2011-09-01            |サードパーティの Google 広告を生成するスクリプトをブロック（Block third-party google AD generators.）<br />● `|``|`fimserve.myspace.com`^`|
|2011-09-01            |ign.com の別名ドメインで広告を生成するスクリプトをブロック（Block AD generators, an alias domain of ign.com .）<br />● `|``|`ign-omy.com`^`|
|2011-09-01            |1x1 画像を使ったり scorecardresearch.com へアクセスするトラッキング生成スクリプトをブロック（Block tracking generators like 1x1 image and beacons by scorecardresearch.com .）<br />● `|``|`wrapper.ign.com`^`|
|2011-09-01            |[悪名高い](http://safeweb.norton.com/report/show?url=osa.pl) [悪名高い](http://www.siteadvisor.com/sites/tic11.osa.pl/msgpage) [悪名高い](http://google.com/safebrowsing/diagnostic?site=osa.pl) [悪名高い](http://www.mywot.com/en/scorecard/osa.pl) サードパーティの Fake AV やフィッシングに使われるドメインをブロック（Block a [notorious](http://safeweb.norton.com/report/show?url=osa.pl) [notorious](http://www.siteadvisor.com/sites/tic11.osa.pl/msgpage) [notorious](http://google.com/safebrowsing/diagnostic?site=osa.pl) [notorious](http://www.mywot.com/en/scorecard/osa.pl) third-party malicious domain FakeAV and phishing.）<br />● `|``|`osa.pl`^`|
|2011-09-01            |1x1 画像を使ったトラッキングをブロック（Block 1x1 image trackings.）<br />● `|``|`atax.ign.com`^`<br />● &random=`*`&size=1x1&<br />● `|``|`ubt.ign.com`^`|
|2011-09-01            |Omniture SiteCatalyst を\*パラノイド\*フィルタ購読でブロック（Block Omniture SiteCatalyst with the **paranoid** subscription.）<br />● /s`_`code/`*`|
|2011-09-01            |広告をブロック（Block ADs.）<br />● &ad`_`url=<br />● /adtext.<br />● =adtext.<br />● `|``|`ads.ign.com`^`|
|2011-08-31            |サードパーティの広告付きブログパーツをブロック（Block third-party blog parts with ADs.）<br />● `|``|`bangluck.co.jp/blog-parts/|
|2011-08-31            |広告をブロック（Block ADs.）<br />● &click=`*`&random=<br />● &random=`*`&referrer=|
|2011-08-31            |迷惑な「環境保護、風力発電」ライトボックスをブロック（Block an annoying "Save Environment, Use Wind Energy" overlay lightbox.）<br />● `|``|`imagevenue.com/interstitial.|
|2011-08-31            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`advertserve.com`^`$third-party|
|2011-08-30            |サードパーティのリンク生成スクリプトを\*パラノイド\*フィルタ購読でブロック（Block third-party link generators with **paranoid** subscription.）<br />● `|``|`widget.zenback.jp`^`$third-party|
|2011-08-30            |広告スクリプトをブロック（Block AD sciripts, reported via Issue Report, investigation by **@dullneko** ）<br />● .TieupNotification.|
|2011-08-30            |広告をブロック（Block ADs.）<br />● /googleadsense-<br />● /googleadsense.<br />● /googleadsense/`*`<br />● /googleadsense`_`|
|2011-08-30            |広告リンクを非表示（Hide AD links.）<br />● ##.ad`_`link|
|2011-08-29            |アマゾン広告画像を読み込むスクリプトを\*パラノイド\*フィルタでブロック（Block amazon AD image loading scripts with **paranoid** filter.）<br />● /ichiba`_`$domain=nicovideo.jp<br />● /ichiba.$domain=nicovideo.jp|
|2011-08-29            |広告スクリプトをブロック（Block AD scripts.）<br />● /live`_`ad.|
|2011-08-29            |psmk2.net での不具合を避けるためホワイトリストに追加。adbg.js と gyoen.minpos.com/delivery/ajs.php?zoneid=76 をブロックすると JavaScript 有効時に common.css が読み込まれない（Added to the whitelist to avoid false positive at psmk2.net. common.css isn NOT loaded if javascript is enabled and adbg.js and gyoen.minpos.com/delivery/ajs.php?zoneid=76 are blocked.）<br />● @@`|``|`psmk2.net/data/js/adbg.$script<br />● @@`|``|`gyoen.minpos.com/delivery/ajs.php?zoneid=76&|
|2011-08-29            |サードパーティのポルノ系アフィリエイト広告をブロック（Block third-party porno affiliates.）<br />● `|``|`hazecash.com`^`$third-party|
|2011-08-29            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`vitalads.net`^`$third-party|
|2011-08-29            |サードパーティのギャンブル系（オンラインカジノ）スクリプトをブロック（Block third-party gamble scripts.）<br />● `|``|`playtech.com`^`$third-party|
|2011-08-28            |77agency.com によるサードパーティのトラッキングをブロック（Block a third-party tracker produced by 77agency.com .）<br />● `|``|`77tracking.com`^`$third-party|
|2011-08-26            |サードパーティの iframe 広告及び e-mail を収集するトラッキングをブロック（Block third-party iframe ADs and trackings collecting e-mails.）<br />● `|``|`sailthru.com`^`$third-party|
|2011-08-26            |1x1 画像を含むサードパーティのトラッキングをブロック（Block third-party trackings including 1x1 images.）<br />● `|``|`verticalacuity.com`^`$third-party|
|2011-08-26            |catchpoint.com による crowdscience.com や fmpub.net へのスクリプト生成をブロック（Block third-party script generators leading to crowdscience.com and fmpub.net, produced by catchpoint.com .）<br />● `|``|`3gl.net`^`|
|2011-08-26            |[悪名高い](http://google.com/safebrowsing/diagnostic?site=financialcontent.com) サードパーティ広告をブロック（Block [notorious](http://google.com/safebrowsing/diagnostic?site=financialcontent.com) third-party ADs.）<br />● `|``|`financialcontent.com`^`$third-party|
|2011-08-26            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`jobthread.com`^`$third-party|
|2011-08-26            |否定条件を追加して不具合レポートで報告されていた businessinsider.com の誤作動を回避（Added a negative condition to avoid a false positive at businessinsider.com reported via Issue Report.）<br />● ##`*`[class`^`="ad-"]:not(body):not(input) -> ##`*`[class`^`="ad-"]:not(body):not(input)**:not(.ad-wallpaper)**|
|2011-08-24            |profiles.google.com での誤作動を避けるために否定条件を追加（Added a NOT condition to avoid a false positive at profiles.google.com .）<br />● ##`*`[class$="-ad"]:not(body):not(input) -> ##`*`[class$="-ad"]:not(body):not(input)**:not([class`^`="a-"])**|
|2011-08-24            |1x1 画像によるアクセス解析をブロック（Block 1x1 images for analytics.）<br />● `|``|`msn.com/br/`*`/null.$image|
|2011-08-24            |トラッキングをブロック（Block trackings.）<br />● /linktracking.$script<br />● `_`gtracking.$script<br />● `|``|`msn.com/br/`*`/navigation.$script<br />● `|``|`msn.com/br/`*`/report.$script|
|2011-08-24            |サイドカラムの広告をブロック（Block ADs in the side culumn.）<br />● `|``|`sankei.jp.msn.com/module/data/|
|2011-08-24            |アクセス解析をブロック（Block analytics.）<br />● `|``|`utm.|
|2011-08-24            |アクセス解析用のリダイレクトするリンクを非表示（Hide redirection links for analytics.）<br />● ##a[href`*`="//rd.userlocal.jp/"]|
|2011-08-23            |サードパーティのリンク生成スクリプトをブロック（Block third-party link generators.）<br />● `|``|`cheernuts.com`^`$third-party|
|2011-08-23            |**パラノイド\*フィルタで広告付き URL 短縮サービスへのリンクを非表示（Hide links of AD url shortner with**paranoid**filter.）**<br />● ##a[href`*`="//adf.ly/"]|
|2011-08-23            |サードパーティのトラッキングをブロック（Block third-party tracking.）<br />● `|``|`maxymiser.$third-party|
|2011-08-22            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`adsyst.biz`^`|
|2011-08-22            |サードパーティのポルノ系広告をブロック（Block third-party porno iframe ADs.）<br />● `|``|`rusrestbest.biz`^`|
|2011-08-22            |ドメイン例外をホワイトリストに移動（Convert domain exceptions to whitelist.）<br />● @@`|``|`aolcdn.com/js/mg2.$domain=autoblog.com<br />● @@`|``|`aolcdn.com/omniunih.$domain=autoblog.com<br />もとに戻す（Roll back to the simple style.）<br />● `|``|`aolcdn.com/js/mg2.$domain=~autoblog.com -> `|``|`aolcdn.com/js/mg2.$script<br />● `|``|`aolcdn.com/omniunih.$domain=~autoblog.com -> `|``|`aolcdn.com/omniunih.$script|
|2011-08-21            |アクセス解析をブロック（Block analytics.）<br />● `|``|`autoblog.com/traffic/|
|2011-08-21            |autoblog.com での不具合を避けるため、ドメイン例外を追加（Added domain exception to avoid false positives at autoblog.com .）<br />● `|``|`aolcdn.com/js/mg2.**$script** -> `|``|`aolcdn.com/js/mg2.**$domain=~autoblog.com**<br />● `|``|`aolcdn.com/omniunih.**$script** -> `|``|`aolcdn.com/omniunih.**$domain=~autoblog.com**|
|2011-08-21            |重複していたフィルタを削除（Eliminated duplicated filters.）<br />● ~~/js/mg2.~~<br />● ~~/omniunih.~~|
|2011-08-20            |doubleclick.net へもリクエストする tealium.com によるタギング universal tag 略して utag をブロック（Block tagging named universal tag, in short utag, produced by tealium.com leading to doubleclick.net .）<br />● /utag.$script|
|2011-08-20            |imdb.com での誤作動を避けるためホワイトリストに追加。いくつかの広告スクリプトをブロックすると再生できない…（Added the followings to the whitelist to avoid false positives. imdb.com sucks! You have to load some AD scripts....）<br />● @@`|``|`doubleclick.net/adj/imdb2.<br />● @@`|``|`imdb.com`^``*`/doubleclick/`*`<br />● @@`|``|`media-imdb.com`^``*`/ads.$script|
|2011-08-20            |`[`PR`]` のような消しカスを非表示（Hide remnants of blocked text AD like `[`PR`]`.）<br />● sankei.jp.msn.com###AD1line<br />● sankei.jp.msn.com###AD2line<br />● sankei.jp.msn.com##.adcenter|
|2011-08-20            |古い非表示要素フィルタを削除（Eliminated an obsolete element hiding filter.）<br />● ~~sankei.jp.msn.com###pt~~|
|2011-08-20            |nikkeibp.co.jp のスクリプトで advinea.com へのリクエストを生成する広告スクリプトをブロック（Block AD scripts connecting to advinea.com used at nikkeibp.co.jp .）<br />● /wsl`_`ad`_`|
|2011-08-20            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`advinea.com`^`$third-party|
|2011-08-19            |nikkeibp.co.jp で使われている JSONP の広告リクエストをブロック（Block AD scripts calling jsonP used at nikkeibp.co.jp .）<br />● /X`_`Store/`*`$script|
|2011-08-19            |スプラッシュ広告スクリプトをブロック（Block splash AD scripts.）<br />● `|``|`itmedia.co.jp`^``*`/sa.$script<br />● `|``|`itmedia.co.jp`^``*`/sa`_``*`.$script|
|2011-08-19            |微調整（Minor adjustment.）<br />● `|``|`atmarkit.co.jp**/parts/**`*`/sa.$script -> `|``|`atmarkit.co.jp**`^`**`*`/sa.$script<br />● `|``|`atmarkit.co.jp**/parts/**`*`/sa`_``*`.$script -> `|``|`atmarkit.co.jp**`^`**`*`/sa`_``*`.$script|
|2011-08-19            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`a9.com`^`$third-party|
|2011-08-19            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● /clicktale-<br />● /clicktale.<br />● /clicktale/`*`<br />● /clicktale`_`|
|2011-08-19            |広告用 iframe をブロック（Block AD iframes.）<br />● `|``|`imdb.com`^``*`/scriptloader.|
|2011-08-19            |1x1 画像を使ったビーコンをブロック（Block 1x1 image beacons.）<br />● `|``|`imdb.com/rd/|
|2011-08-19            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● /clickstream-<br />● /clickstream.<br />● /clickstream/`*`<br />● /clickstream`_`|
|2011-08-19            |0x0 iframe のようなサードパーティ広告をブロック（Block third-party ADs like 0x0 iframes.）<br />● /doubleclick-<br />● /doubleclick.<br />● /doubleclick/`*`<br />● /doubleclick`_`|
|2011-08-18            |検索結果ページが表示されない不具合を避けるためにコメントアウト（Commented out to avoid false positives on google custom search result pages, reported via Issue Report.）<br />● /show`_`afs`_` -> ! /show`_`afs`_`<br />● `|``|`google.co`*`/afsonline/ -> ! `|``|`google.co`*`/afsonline/|
|2011-08-18            |body タグ直下の要素を非表示にして画面が表示されなくなる不具合を避けるためドメイン例外を追加（Added a domain exception to avoid false positive reported via Issue Report.）<br />● ##`*`[id$="-ad"]:not(body):not(input) -> ~tcmagazine.com##`*`[id$="-ad"]:not(body):not(input)|
|2011-08-17            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`aseadnet.com`^`$third-party|
|2011-08-17            |ajax 広告リクエストをブロック（Block ajax AD requests.）<br />● `|``|`tomshardware.com`^``*`indexAjax.php?ctrl=ajax`_`price<br />● `|``|`tomsguide.com`^``*`indexAjax.php?ctrl=ajax`_`price|
|2011-08-17            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`crosspixel.net`^`$third-party<br />● `|``|`demdex.net`^`$third-party<br />● /demdex.$script|
|2011-08-15            |サードパーティのポルノ系 iframe 広告をブロック（Block third-party porno iframe ADs.）<br />● `|``|`javplus.com`^`$third-party|
|2011-08-15            |サードパーティのポルノ系 iframe リンク生成広告をブロック（Block third-party porno iframe link generators.）<br />● `|``|`plugrush.com`^`$third-party|
|2011-08-15            |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`atmarkit.co.jp/parts/`*`/sa`_``*`.$script<br />● `|``|`atmarkit.co.jp/parts/`*`/sa.$script|
|2011-08-14            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`traffichaus.com`^`|
|2011-08-14            |サードパーティのアクセス解析をブロック（Block a third-party analytics.）<br />● `|``|`ip-label.net`^`$third-party|
|2011-08-14            |[悪名高い](http://www.mywot.com/en/scorecard/allosponsor.com) サードパーティ広告をブロック（Block [notorious](http://www.mywot.com/en/scorecard/allosponsor.com) third-party ADs.）<br />● `|``|`allosponsor.com`^`$third-party|
|2011-08-14            |[悪名高い](http://www.mywot.com/en/scorecard/effiliation.com) サードパーティ広告をブロック（Block [notorious](http://www.mywot.com/en/scorecard/effiliation.com) third-party ADs.）<br />● `|``|`effiliation.com`^`$third-party|
|2011-08-14            |yieldmanager.com への iframe 広告を生成するスクリプトをブロック（Block third-party iframe AD generators leading to yieldmanager.com .）<br />● `|``|`wikiodeliv.com`^`|
|2011-08-14            |0x0 画像を含む広告生成するスクリプトをブロック（Block third-party AD generators including 0x0 images.）<br />● `|``|`adsafe.fr`^`|
|2011-08-14            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`comscore.com`^`$third-party<br />● `|``|`meltwaternews.com`^`$third-party|
|2011-08-13            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`caribbeancom.com`^`$third-party<br />● `|``|`trekmedia.net`^`|
|2011-08-12            |[悪名高い](http://www.siteadvisor.com/sites/club-ama.com/msgpage)サードパーティのポルノ系広告をブロック（Block [notorious](http://www.siteadvisor.com/sites/club-ama.com/msgpage) third-party iframe porno ADs.）<br />● `|``|`club-ama.com`^`$third-party|
|2011-08-12            |アフィリエイトリンクを非表示（Hide affiliate links.）<br />● ##a[href`*`="/aftype-"]|
|2011-08-11            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`velmedia.net`^`<br />● `|``|`vuiads.net`^`<br />● `|``|`cruiseflorida.com`^`$third-party|
|2011-08-09            |オプションの微調整（Minor option adjustment.）<br />● `|``|`minpos.com`^` -> `|``|`minpos.com`^`**$third-party**|
|2011-08-09            |広告スクリプトをブロック（Block Ad scripts.）<br />● /data/js/ad|
|2011-08-09            |trustclick.ne.jp にアクセスし 0x0 トラッキング画像を生成するスクリプトをブロック（Block scripts generating a trustclick.ne.jp script and 0x0 tracking image.）<br />● /trustclick.|
|2011-08-09            |オプションを調整（Minor option adjustment.）<br />● `|``|`trustclick.ne.jp`^`**$third-party** -> `|``|`trustclick.ne.jp`^`|
|2011-08-09            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`sitebro.com`^`<br />● `|``|`sitebro.com.tw`^`<br />● `|``|`sitebro.net`^`$third-party<br />● `|``|`sitebro.tw`^`$third-party|
|2011-08-09            |YouTube を [HTML5](http://www.youtube.com/html5) で再生できない原因となっているフィルタをコメントアウト（Commented out a YouTube HTML5 false positive filter, reported as Issue 22 (on Google Code).）<br />● `|``|`o-o.preferred. -> **!** `|``|`o-o.preferred.|
|2011-08-08            |coremetrics.com のスクリプトをブロック（Block a script of coremetrics.com .）<br />● /eluminate.$script|
|2011-08-07            |サードパーティのポップアップ広告をブロック（Block third-party popups.）<br />● `|``|`565882.com`^`$third-party|
|2011-08-07            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`onetad.com`^`$third-party<br />● `|``|`cnxad.com`^`$third-party<br />● `|``|`egooad.com`^`$third-party<br />● `|``|`qiyou.com`^`$third-party<br />● `|``|`union178.com`^`<br />● `|``|`unionli.com`^`$third-party|
|2011-08-07            |アクセス解析をブロック（Block analytics.）<br />● `|``|`adobe.com`^``*`/deeppurple.$script|
|2011-08-05            |一時的に不具合のあるフィルタをコメントアウト。もっと詳細なフィルタが必要かも（Temporarily commented out a false positive filter, reported via Issue Report. More concrete filter is required.）<br />● ##a[href`*`="lrd.yahoo.com"] -> ! ##a[href`*`="lrd.yahoo.com"]|
|2011-08-04            |バナー広告とアクセス解析をブロック（Block banner ADs and analytics.）<br />● `|``|`ekitan.com/eco/<br />● `|``|`log.ekitan.com`^`|
|2011-08-04            |パラノイドフィルタを微調整（Minor adjustment in the paranoid filter.）<br />● ##a[href`*`="amazon."][href`*`="/o/ASIN/"][href`*`="-22**/**"] -> ##a[href`*`="amazon."][href`*`="/o/ASIN/"][href`*`="-22"]|
|2011-08-03            |Amazon アフィリエイトリンクを非表示にする実験的なフィルタを\*パラノイド\*に追加（(experimental)Hide Amazon affiliate ADs with the **paranoid** filter.）<br />● ##a[href`*`="amazon."][href`*`="/exec/obidos/ASIN/"][href`*`="-22/"]<br />● ##a[href`*`="amazon."][href`*`="/o/ASIN/"][href`*`="-22/"]<br />● ##a[href`*`="amazon."][href`*`="/gp/product/"][href`*`="&tag="][href`*`="-22&"]<br />● ##a[href`*`="amazon."][href`*`="%26tag%3D"][href`*`="-22%26"]|
|2011-08-03            |amazon のフィルタをより汎用に微調整（Made amazon filters more generic.）<br />● `|``|`rcm**-jp**.amazon.co.jp`^`$third-party -> `|``|`rcm**`*`**.amazon.$third-party<br />● `|``|`ws.amazon.**co.jp`^`**$third-party -> `|``|`ws.amazon.$third-party<br />● `|``|`assoc-amazon.**jp`^`**$third-party -> `|``|`assoc-amazon.$third-party|
|2011-08-03            |1x1 画像を使ったトラッキングとその別名ドメインをブロック（Block third-party 1x1 image trackings and its alias domain.）<br />● `|``|`sayyac.com`^`$third-party<br />● `|``|`sayyac.net`^`|
|2011-08-03            |ero-advertising.com の別名ドメインをブロック（Block an alias domain of ero-advertising.com .）<br />● `|``|`data-ero-advertising.com`^`|
|2011-08-03            |トラッキングをブロック（Block trackings.）<br />● `|``|`asciimw-apis.jp/ut/<br />● `|``|`asciimw-apis.jp/lpo/|
|2011-08-03            |誤作動していた非表示フィルタを削除（Eliminated false positive element-hiding filters.）<br />● ascii.jp###sideL<br />● ascii.jp##div.sideL and an obsolete filter.）<br />●  ascii.jp##div.bargain|
|2011-08-02            |**パラノイドフィルタ\*で非 facebook ユーザーにとって無駄なサードパーティのスクリプトをブロック（Block third-party facebook scripts which are useless for those who are no facebook users, with the**paranoid filter**.）**<br />● `|``|`connect.facebook.com`^`$domain=~facebook.com|
|2011-07-30            |バナー広告をブロック（Block AD banners.）<br />● `|``|`img.kakaku.com/images/`*`/set/bn`_`$image|
|2011-07-30            |背が高過ぎて本文までを遠ざけているタイトルイメージ画像をブロック（Block too thick title images above article body.）<br />● `|``|`wa-dan.com/article/images/title.$image|
|2011-07-29            |サードパーティの広告ウィジェットをブロック（Block third-party AD widgets.）<br />● `|``|`outbrain.com`^`$third-party|
|2011-07-29            |利用情報をリークするリクエストをブロック（Block usage statistics leaks.）<br />● `|``|`youtube.com/set`_`awesome?|
|2011-07-29            |204 レスポンスを返すリクエストをブロック（Block 204 No Content requests.）<br />● `|``|`youtube.com/get`_`video?|
|2011-07-29            |既存のフィルタを微調整して 204 レスポンスを返すリクエストもブロック（Modified existing filter to cover "s.youtube.com/stream`_`204?" 204 No Content requests.）<br />● `|``|`youtube.com**/s?** -> `|``|`**s.**youtube.com`^`|
|2011-07-29            |パラノイドフィルタのバグを修正（Adjusted to block third-party Facebook Connect properly with the paranoid filter.）<br />● `|``|`connect.facebook.com`^`$domain=~facebook.**com** -> `|``|`connect.facebook.**net**`^`$domain=~facebook.com|
|2011-07-29            |1x1 画像を使ったサードパーティのトラッキングをブロック（Block third-party trackings using a 1x1 image.）<br />● `|``|`thefilter.com`^`$third-party|
|2011-07-29            |サードパーティのトラッキングとその別名ドメインをブロック（Block third-party trackings and its alias domain.）<br />● `|``|`visiblemeasures.com`^`$third-party<br />● `|``|`viewablemedia.net`^`|
|2011-07-29            |[悪名高い](http://www.mywot.com/en/scorecard/exelator.com) exelate.com によるサードパーティの 1x1 画像及びクッキーを使ったトラッキングをブロック（Block third-party [notorious](http://www.mywot.com/en/scorecard/exelator.com) 1x1 image and cookie tracking by exelate.com .）<br />● `|``|`exelator.com`^`|
|2011-07-29            |トラッキング用リクエストをブロック（Block tracking requests.）<br />● `|``|`dailymotion.com/behavior/<br />● `|``|`dailymotion.com/history/|
|2011-07-29            |1x1 画像を使ったトラッキングをブロック（Block 1x1 image trackings.）<br />● `|``|`sense.dailymotion.com`^`|
|2011-07-29            |トラッキングをブロック（Block trackings.）<br />● `|``|`youtube.com/ptracking?<br />● `|``|`o-o.preferred.|
|2011-07-29            |ムービープレーヤー背景バナー広告をブロック（Block player background banner ADs.）<br />● `|``|`ytimg.com`^``*``_`background`_`$image<br />● `|``|`ytimg.com`^``*``_`banner`_`$image|
|2011-07-29            |google と pinba のアクセス解析プラグインをブロック（Block analytics plugins by google and pinba.）<br />● `|``|`dmcdn.net/flash/dmplayer`*`/plugins/|
|2011-07-29            |トラッキングをブロック（Block trackings.）<br />● `|``|`dailymotion.com/track/<br />● `|``|`dailymotion.com/logger/|
|2011-07-29            |広告生成スクリプトをブロック（Block AD generators.）<br />● `|``|`dailymotion.com`*`/masscast/|
|2011-07-28            |サードパーティ埋め込みサイトでの不具合を避けるためにコメントアウトした。サードパーティに関してはもう少し細かいルールにすべきかも（Commented out to avoid false positives @ third-party embeded web sites.）<br />● **!**`|``|`megaupload.com`^`$third-party|
|2011-07-28            |サードパーティの[評判の悪い](http://www.mywot.com/en/scorecard/chatango.com)チャットサービスを\*パラノイドフィルタ\*でブロック（Block third-party [notorious](http://www.mywot.com/en/scorecard/chatango.com) chat service with the **paranoid** filter.）<br />● `|``|`chatango.com`^`$third-party|
|2011-07-28            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`blinkdr.com`^`$third-party|
|2011-07-27            |サードパーティのリファラーを使ったキーワード解析をブロック（Block third-party referer analyzer for search keywords .）<br />● `|``|`bitocean.info`^`|
|2011-07-27            |brandscreen.com の 1x1 画像を使ったトラッキングをブロック（Block third-party 1x1 tracking images provided by brandscreen.com .）<br />● `|``|`rtbidder.net`^`|
|2011-07-26            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`recreativ.ru`^`$third-party|
|2011-07-25            |atwola.com へのリクエストを生成するスクリプトをブロック（Block an AD generator leading to atwola.com .）<br />● `|``|`aolcdn.com/ads/|
|2011-07-25            |広告をブロック（Block ADs.）<br />● /ad`_`keyword`_`<br />● /show`_`afs`_`<br />● `|``|`google.co`*`/afsonline/<br />● /ad/200`_`|
|2011-07-23            |煩雑な tudou.com のサポートを断念（Droped support for tudou.com .）<br />● ~~`|``|`tudou.com/framepage/~~<br />● ~~`|``|`tudouui.com/`*`/saleloader`_`~~<br />● ~~`|``|`stat.tudou.com`^`~~<br />● ~~`|``|`stats.tudou.com`^`~~<br />● ~~`|``|`v2.tudou.com`^`~~<br />● ~~`|``|`tdimg.com/sales/~~<br />● ~~`|``|`tdimg.com/board/~~|
|2011-07-23            |[悪名高い](http://www.mywot.com/en/scorecard/displaymarketplace.com)サードパーティの 1x1 トラッキング 画像をブロック（Block [notorious](http://www.mywot.com/en/scorecard/displaymarketplace.com) third-party tracking by 1x1 images.）<br />● `|``|`displaymarketplace.com`^`|
|2011-07-23            |doubleclick.net への広告生成スクリプトをブロック（Block AD(doubleclick.net) generators.）<br />● `|``|`meebo.com`^`$third-party|
|2011-07-23            |vgtv.no で誤作動するフィルタをコメントアウト。もう少し詳細なルールに変更する必要ありか（Commented out to avoid a false positive at vgtv.no .）<br />● `|``|`videoplaza.tv`^` -> **!**`|``|`videoplaza.tv`^`|
|2011-07-22            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`choi-m.com`^`$third-party|
|2011-07-21            |HTTPS の検索結果をカバーするようにした（Added support for HTTPS Google search result pages.）<br />● www.google.com,www.google.co.jp###mbEnd -> **encrypted.google.com,**www.google.com,www.google.co.jp###mbEnd<br />● www.google.com,www.google.co.jp###rtpl -> **encrypted.google.com,**www.google.com,www.google.co.jp###rtpl<br />● www.google.com,www.google.co.jp###tads.c -> **encrypted.google.com,**www.google.com,www.google.co.jp###tads.c<br />● www.google.com,www.google.co.jp###tadsb.c -> **encrypted.google.com,**www.google.com,www.google.co.jp###tadsb.c<br />● ! false positive.）<br />● When searching for "1x1" or 0 result, no contents are displayed... Reported by liesel.einstein<br />● ! www.google.com,www.google.co.jp###topstuff -> ! **encrypted.google.com,**www.google.com,www.google.co.jp###topstuff<br />● www.google.com,www.google.co.jp###wmxmsg -> **encrypted.google.com,**www.google.com,www.google.co.jp###wmxmsg<br />● ! Added for custom search, false positive occured at google notebook reported via Issue Report, fixed by @dullneko<br />● www.google.com,www.google.co.jp##.ra:not([class`*`="jb"]) -> **encrypted.google.com,**www.google.com,www.google.co.jp##.ra:not([class`*`="jb"])<br />● www.google.com,www.google.co.jp##.ts[style`*`="height:"][style`*`="92px"] -> **encrypted.google.com,**www.google.com,www.google.co.jp##.ts[style`*`="height:"][style`*`="92px"]|
|2011-07-21            |アクセス解析をブロック（Block analytics.）<br />● `|``|`stat.tudou.com`^`<br />● `|``|`stats.tudou.com`^`|
|2011-07-21            |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`tudouui.com/`*`/saleloader`_`<br />● `|``|`v2.tudou.com`^`|
|2011-07-21            |バナー広告をブロック（Hide banner ADs.）<br />● ##.ad`_`banner<br />● ##.bannerad<br />● ##.bannerAd|
|2011-07-19            |バナー広告を非表示（Hides banner ADs.）<br />● wired.jp###rectangle -> **gqjapan.jp,**wired.jp###rectangle<br />● gqjapan.jp,wired.jp###tile|
|2011-07-17            |headlines.yahoo.co.jp で「私もそう思う」ボタンの投票数が表示されない誤作動を避ける為、否定条件を微調整した（Fixed to avoid false positives @ headlines.yahoo.co.jp reported via Issue Report .）<br />● yahoo.co.jp##`*`[id`^`="ad"]:not([id`^`="addr"]) -> yahoo.co.jp##`*`[id`^`="ad"]:not([id`^`="add"])|
|2011-07-15            |tudou.com の広告をブロック（Block ADs at tudou.com .）<br />● `|``|`tdimg.com/sales/<br />● `|``|`tdimg.com/board/<br />● `|``|`tudou.com/framepage/|
|2011-07-15            |広告スクリプトをブロック（Block AD scripts.）<br />● /adcontrol-<br />● /adcontrol.<br />● /adcontrol/`*`<br />● /adcontrol`_`|
|2011-07-15            |サードパーティの [悪名高い](http://google.com/safebrowsing/diagnostic?site=alibaba.com) iframe 広告をブロック（Block [notorious](http://google.com/safebrowsing/diagnostic?site=alibaba.com) third-party iframe ADs.）<br />● `|``|`alibaba.com`^`$third-party|
|2011-07-15            |サードパーティの [悪名高い](http://google.com/safebrowsing/diagnostic?site=utherverse.com) iframe ポルノ広告をブロック（Block [notorious](http://google.com/safebrowsing/diagnostic?site=utherverse.com) third-party iframe porn ADs.）<br />● `|``|`utherverse.com`^`$third-party|
|2011-07-15            |広告スクリプトをブロック（Block AD scripts.）<br />● `_`ad`_`statistics-<br />● `_`ad`_`statistics.<br />● `_`ad`_`statistics/<br />● `_`ad`_`statistics`_`<br />● /ad`_`statistics-<br />● /ad`_`statistics.<br />● /ad`_`statistics/`*`<br />● /ad`_`statistics`_`|
|2011-07-15            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`gigya.com`^`$third-party|
|2011-07-15            |不適切なクラス名が原因で発生していた不具合を回避するドメイン例外を追加（Added an exceptional domain to avoid false positive, which is originally caused with inappropriate class names.）<br />● ##`*`[class`*`="advertisement"]:not(body):not(input) -> ~slideboom.com##`*`[class`*`="advertisement"]:not(body):not(input)|
|2011-07-14            |空の広告表示領域を非表示（Hide AD boxes.）<br />● yahoo.co.jp##`*`[id`^`="pos-"]:not([id="pos-s"])<br />● yahoo.co.jp##`*`[class**="pos-"]**|
|2011-07-13            |サードパーティの iframe オーバーレイ広告をブロック（Block third-party overlay iframe ADs.）<br />● `|``|`clicmanager.fr`^`$third-party|
|2011-07-13            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`streamstreaming.com`^`$third-party|
|2011-07-13            |[悪意のあるドメイン](http://www.siteadvisor.com/sites/telecharger-vlc.org/msgpage) をブロック（Block a [malicious domain](http://www.siteadvisor.com/sites/telecharger-vlc.org/msgpage).）<br />● `|``|`telecharger-vlc.org`^`|
|2011-07-13            |kenshoo.com によるサードパーティの悪名高いトラッキングをブロック（Block third-party [notorious](http://google.com/safebrowsing/diagnostic?site=xg4ken.com) tracking by kenshoo.com .）<br />● `|``|`xg4ken.com`^`|
|2011-07-12            |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`kakaku.com`^``*`/Rdm|
|2011-07-12            |静的なアフィリエイトのリンクを非表示（Hide static affiliate links.）<br />● ##a[href`*`="/dlaf/=/"]|
|2011-07-12            |フィルタ条件を微調整（Minor adjustment.）<br />● `|``|`megaporn.com/video/js/onhover.$script -> `|``|`megaporn.com/**`*`**/onhover.$script<br />● `|``|`megaupload.com/js/onhover.$script -> `|``|`megaupload.com/**`*`**/onhover.$script<br />● `|``|`megavideo.com/js/onhover.$script -> `|``|`megavideo.com/**`*`**/onhover.$script|
|2011-07-12            |メールアドレス収集用の迷惑なオーバーレイ広告をブロック（Block annoying overlay AD scripts collecting e-mail addressess.）<br />● /listcollector/`*`$script|
|2011-07-12            |広告スクリプトをブロック（Block an AD script.）<br />● `|``|`megaporn.com/video/js/onhover.$script|
|2011-07-11            |サードパーティのフラッシュ広告をブロック（Block third-party flash banner ADs.）<br />● `|``|`open-mind.vc`^`|
|2011-07-11            |広告設定スクリプトをブロック（Block AD config scripts.）<br />● `_`google`_`afc-<br />● `_`google`_`afc.<br />● `_`google`_`afc/`*`<br />● `_`google`_`afc`_`|
|2011-07-11            |0x0 の見えないカウンター画像をブロック（Block 0x0 invisible counter image.）<br />● `|``|`utamap.com/cgi-sys/Count.|
|2011-07-11            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`utamap.com/banner/|
|2011-07-11            |0x0 iframe をブロック（Block 0x0 iframes.）<br />● `|``|`access.utamap.com`^`|
|2011-07-11            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`yfum.com`^`$third-party|
|2011-07-11            |コンテンツ埋め込み型広告をブロック（Block third-party content-embeded ADs.）<br />● `|``|`fnac.com`^`$third-party|
|2011-07-11            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`hebdotop.com`^`$third-party|
|2011-07-11            |サードパーティのランキング統計用画像をブロック（Block third-party images used for calculating rankings.）<br />● `|``|`hit-parade.com`^`$third-party|
|2011-07-10            |ポップアップ広告用 CSS をブロック（Block popup css.）<br />● `|``|`uploadstation.com/styles/popup.|
|2011-07-10            |ポップアップ広告をブロック（Block popups.）<br />● /popup/promotion`_`|
|2011-07-10            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`adserve.com`^`$third-party|
|2011-07-10            |href をスイッチする迷惑なスクリプトをブロック（Block annoying switching href scripts.）<br />● `|``|`xhamster.com/js/mediagra.$script|
|2011-07-10            |スクリプトを使ったカウンターをブロック（Block script counters.）<br />● /statcounter.$~image|
|2011-07-10            |サードパーティのポルノ iframe 広告をブロック（Block third-party porno iframe ADs.）<br />● `|``|`mediagra.com`^`$third-party|
|2011-07-10            |[実験的] オーバーレイ広告をブロック（[Experimental](Experimental.md) Block overlay ADs.）<br />● `|``|`megavideo.com/top.swf|
|2011-07-10            |広告をブロック（Block ADs.）<br />● `|``|`megavideo.com/ad`_`|
|2011-07-10            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`megaupload.com`^`$third-party|
|2011-07-10            |twitter.com でコメントアウトしていたフィルタを復活、新たに派生フィルタを１つ追加（Restored commented out filters on twitter.com and add a new sibling filter.）<br />● **!** /promos/random`_` -> /promos/random`_`<br />● **!** ?**`*`**promo`_`type= -> ?promo`_`type=<br />● &promo`_`type=|
|2011-07-09            |パラメータを使ったサブリクエストをブロック。現在のところ、既存のフィルタ `|``|`youtube.com/s? と同じ働き（Block sub-requests with parameters, sharing the same target with `|``|`youtube.com/s?）<br />● `|``|`s2.youtube.com`^`|
|2011-07-08            |誤作動を避けるため、 ~~オプションを追加~~ 連結されたスクリプトとスタイルシートをホワイトリストに追加（Added ~~an option~~ to the whitelist to avoid false positives, reported in the Issue\_Report. Thanx **@dullneko** for investigation.）<br />● /ads/`*` -> ~~/ads/`*`**$~stylesheet**~~ -> @@`|``|`yimg.com/zz/combo?|
|2011-07-08            |サードパーティの動的リンク変換スクリプト（ http://adf.ly/js/link-converter.js ）をブロック（Block third-party dynamic link-converting scripts.）<br />● `|``|`adf.ly`^`$third-party|
|2011-07-08            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`eyewonder.com`^`$third-party|
|2011-07-08            |Geo Location を使った広告自動生成スクリプトをブロック（Block AD generators by geo location.）<br />● `|``|`smart.allocine.fr`^`<br />● `|``|`smart2.allocine.fr`^`|
|2011-07-08            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● /images/banner/`*`$third-party<br />● /images/banners/`*`$third-party|
|2011-07-08            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`sensic.net`^`$third-party|
|2011-07-07            |フィルタの微調整（Minor adjustment for better performance.）<br />● /ad.asp -> /ad.asp? , /ad.asp`|` , /ad.aspx? , /ad.aspx`|`|
|2011-07-07            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`videoplaza.tv`^`|
|2011-07-07            |サードパーティのポップアップ広告とその別名ドメインをブロック（Block third-party popup ADs and its alias domain.）<br />● `|``|`blogbang.com`^`$third-party<br />● `|``|`bb-static.com`^`|
|2011-07-07            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`cedexis.com`^`$third-party<br />● `|``|`worldlogger.com`^`|
|2011-07-07            |サードパーティの [悪名高い](http://google.com/safebrowsing/diagnostic?site=ebuzzing.com) 広告をブロック（Block third-party [notorious](http://google.com/safebrowsing/diagnostic?site=ebuzzing.com) ADs.）<br />● `|``|`ebuzzing.com`^`$third-party|
|2011-07-07            |誤作動を避けるため、ドメイン例外を追加（Added domain exception to avoid false positives.）<br />● `|``|`yandex.st`^`$domain=~yandex.ru -> `|``|`yandex.st`^`$domain=~yandex.ru**`|`~yandex.ua**|
|2011-07-07            |iframe 広告をブロック（Block iframe ADs.）<br />● `|``|`megavideo.com/mcad.|
|2011-07-07            |誤作動を避けるため、ホワイトリストに追加（Added to the whitelist to avoid false positives with `|``|`adimg..）<br />● @@`|``|`teacup.com/rchat-common/|
|2011-07-07            |adlantis.jp の別名ドメインをブロック（Block an alias domain of adlantis.jp .）<br />● `|``|`adimg.net`^`|
|2011-07-06            |AdBan の誤作動を避けるため、ホワイトリストに追加（Added to the whitelist to avoid false positives.）<br />● @@`|``|`advertban.com`^`$elemhide|
|2011-07-06            |評判の悪いサードパーティのオーバーレイ広告をブロック（Block third-party [notorious1](http://www.siteadvisor.com/sites/sharecash.org/msgpage) [notorious2](http://www.mywot.com/en/scorecard/sharecash.org) and annoying overlay ADs.）<br />● `|``|`sharecash.org`^`$third-party|
|2011-07-06            |quantserve.com を含むサードパーティ・スクリプトをブロック（Block third-party scripts which sadly include quantserve.com .）<br />● `|``|`intensedebate.com`^`$third-party|
|2011-07-06            |広告をブロック（Block ADs.）<br />● /ad`_`common.<br />● /ad`_`parts.|
|2011-07-05            |広告をブロック（Block ADs.）<br />● /ad.asp|
|2011-07-04            |バナー広告を非表示（Hide banner ADs.）<br />● wired.jp###rectangle|
|2011-07-04            |サードパーティのビデオ広告をブロック（Block third-party video ADs.）<br />● `|``|`tubemogul.com`^`$third-party|
|2011-07-04            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`gaug.es`^`$third-party|
|2011-07-04            |freewheel.tv の別名ドメインを使ったサードパーティのビデオ広告をブロック（Block third-party video ADs by freewheel.tv .）<br />● `|``|`fwmrm.net`^`|
|2011-07-02            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`ringtonepartner.com`^`|
|2011-07-02            |アクセス解析をブロック（Block analytics.）<br />● `|``|`nsm.shinobi.jp`^`|
|2011-07-02            |静的な広告を非表示（Hide static ADs.）<br />● ##a[href`*`="harvest-z.jp"]|
|2011-07-02            |サードパーティの広告生成スクリプトをブロック（Block third-party AD generators.）<br />● `|``|`syoh.jp`^`$third-party|
|2011-07-02            |リンク自動生成スクリプトをブロック（Block link generators.）<br />● `|``|`blogroll.livedoor.net`^`|
|2011-07-01            |0x0 iframe 生成など悪名高いツールバーを\*パラノイドフィルタ\*でブロック（Block [notorious1](http://www.siteadvisor.com/sites/conduit.com/msgpage) [notorious2](http://www.mywot.com/en/scorecard/conduit.com) toolbar including 0x0 iframe generator with the **paranoid filter** .）<br />● `|``|`conduit.com`^`$third-party|
|2011-07-01            |誤訳が根本的な原因だが、ひとまず誤作動を避けるためホワイトリストに追加（Added to the white list to avoid false positives. The root cause is incorrect translation...orz.）<br />● @@`|``|`uec.ac.jp/about/advertisement/$elemhide|
|2011-07-01            |検索キーワード解析をブロック（Block Search keyword tapping.）<br />● `|``|`fc2.com/fc2se.$script|
|2011-07-01            |seoparts.net の別名ドメインをブロック（Block an alias domain of seoparts.net）<br />● `|``|`seoparts.com`^`|
|2011-07-01            |i2i.jp のフィルタをまとめた（Merged i2i.jp）<br />● `|``|`**ac`*`.**i2i.jp`^` , `|``|`**rc`*`.**i2i.jp`^` -> `|``|`i2i.jp`^`$third-party|
|2011-07-01            |garss.jp の別名ドメインをブロック（Block an alias domain of garss.jp）<br />● `|``|`garss.tv`^`$third-party|
|2011-07-01            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`shinobi.jp/analyze/|
|2011-07-01            |trackword.net のフィルタをまとめた（Merged trackword.net）<br />● `|``|`**ads.**trackword.net`^` , `|``|`**az.**trackword.net`^` , `|``|`**script.**trackword.net`^`$third-party -> `|``|`trackword.net`^`$third-party|
|2011-06-30            |バナー広告をブロック（Hide side banner ADs.）<br />● ###sideadbnr|
|2011-06-29            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`besonders.ru`^`$third-party<br />● `|``|`ddestiny.ru`^`$third-party<br />● `|``|`nekki.ru`^`$third-party|
|2011-06-29            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`viglink.com`^`$third-party|
|2011-06-28            |サードパーティの rubiconproject.com 広告生成スクリプトと、同時に使用される loading-resource.com をブロック（Block third-party rubiconproject.com AD and tracking generators like 1x1 images used with loading-resource.com .）<br />● `|``|`adurr.com`^`<br />● `|``|`loading-resource.com`^`|
|2011-06-28            |広告をブロック（Block ADs.）<br />● /adplugin-<br />● /adplugin.<br />● /adplugin/`*`<br />● /adplugin`_`<br />● `_`AdPlugin-<br />● `_`AdPlugin/`*`<br />● `_`AdPlugin`_`<br />● ?id`_`promo=|
|2011-06-27            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● /cgi-bin/webtrend/`*`|
|2011-06-27            |サードパーティのフローティング広告をブロック（Block third-party floating ADs.）<br />● `|``|`huagu.com`^`$third-party|
|2011-06-27            |広告画像をブロック（Block AD images.）<br />● /ad-images/`*`<br />● /ad-image/`*`<br />● /ad/image-<br />● /ad/image.<br />● /ad/image/`*`<br />● /ad/image`_`<br />● /ad/images-<br />● /ad/images.<br />● /ad/images/`*`<br />● /ad/images`_`<br />● /ad`_`image-<br />● /ad`_`image.<br />● /ad`_`image/`*`<br />● /ad`_`image`_`<br />● /ad`_`images-<br />● /ad`_`images.<br />● /ad`_`images/`*`<br />● /ad`_`images`_`|
|2011-06-27            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`realclick.co.kr`^`$third-party, `|``|`realclick.cn`^` Block third-party floating ADs.）<br />● `|``|`huagu.com`^`$third-party Block third-party trackings.）<br />● `|``|`ymads.com`^`$third-party<br />● `|``|`realclick.co.kr`^`$third-party<br />● `|``|`realclick.cn`^`|
|2011-06-26            |パラメータ付き 1x1 画像をブロック（Block 1x1 images with parameters.）<br />● `|``|`t.vimeo.com`^`|
|2011-06-26            |[悪名高い](http://google.com/safebrowsing/diagnostic?site=blogupp.com) サードパーティ広告をブロック（Block third-party [notorious](http://google.com/safebrowsing/diagnostic?site=blogupp.com) ADs.）<br />● `|``|`blogupp.com`^`$third-party|
|2011-06-26            |アクセス解析をブロック（Block analytics by PIXNET.）<br />● `|``|`pixanalytics.com`^`<br />● `|``|`pixplug.in`^`|
|2011-06-25            |広告をブロック（Block ADs.）<br />● /adv1/`*`|
|2011-06-25            |アクセス解析をブロック（Block analytics.）<br />● `|``|`effectivemeasure.net`^`$third-party|
|2011-06-25            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`antventure.com`^`<br />● `|``|`zwaar.org`^`|
|2011-06-25            |広告プラグインをブロック。ただし、cnettv.cnet.com では広告ブロックを停止するよう警告メッセージが出る（Block an AD plugin though these cause false positives at cnettv.cnet.com.）<br />● `|``|`cbsinteractive.com/plugins/adp/<br />● `_`AdPlugin.|
|2011-06-25            |cnettv.cnet.com での誤作動を避けるため、ホワイトリストに追加（Added to whitelist to avoid false positives at cnettv.cnet.com .）<br />● @@`|``|`i.i.com.com/cnwk.1d/html/rb/|
|2011-06-25            |複数の複製サイトで使われるフィルタを汎用化（Converted to more generic filter to cover cloned pages.）<br />● `|``|`imagecarry.com/njoks`_`imagecarry.$script -> /njoks`_`$script|
|2011-06-23            |プロモーション広告を非表示（Hide promoted tweets.）<br />● twitter.com##.promoted-tweet|
|2011-06-23            |誤作動を避けるためにドメイン例外オプションを追加（Added domain exception option to avoid false positives.）<br />● `|``|`yandex.st`^` -> `|``|`yandex.st`^`$domain=~yandex.ru|
|2011-06-23            |サードパーティのポルノ系広告スクリプトをブロック（Blcok third-party popup scripts.）<br />● `|``|`imagecarry.com/njoks`_`imagecarry.$script|
|2011-06-23            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`vs.com`^`$third-party<br />● `|``|`flirt4free.com`^`$third-party|
|2011-06-22            |サードパーティのポップアンダー広告をブロック（Block third-party popunder ADs.）<br />● `|``|`click2cash.lt`^`$third-party|
|2011-06-22            |サードパーティのポルノ系広告をブロック（Block third-party porno iframe ADs.）<br />● `|``|`pornografish.com`^`$third-party|
|2011-06-22            |サードパーティのゲーム広告をブロック（Block third-party game ADs.）<br />● `|``|`exoplanetwar.com`^`$third-party|
|2011-06-22            |WebTrends スクリプトをブロック（Block WebTrends scripts.）<br />● /webtrendsscript.$script|
|2011-06-22            |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`megavideo.com/js/onhover.$script|
|2011-06-22            |サードパーティのアクセス解析とトラッキングをブロック（Block third-party analytics and tracker.）<br />● `|``|`hm.baidu.com`^`|
|2011-06-22            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`kingdun.net`^`$third-party|
|2011-06-22            |ライブチャットをパラノイドフィルタでブロック（Block third-party Live chat with paranoid filter.）<br />● `|``|`zoosnet.net`^`$third-party|
|2011-06-22            |古いフィルタを削除（Eliminated obsolete filters.）<br />● ~~computerworld.jp###ad1line~~<br />● ~~computerworld.jp##.ad1line~~|
|2011-06-22            |静的なバナー広告を非表示（Hide static banner ADs.）<br />● computerworld.jp##.adve\_rec|
|2011-06-21            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`flashtalking.com`^`$third-party|
|2011-06-21            |広告をブロック（Block ADs.）<br />● &adtype=|
|2011-06-21            |ヘッダー部分のバナー広告を非表示（Hide header banner ADs.）<br />● japan.internet.com###head-mid|
|2011-06-21            |プロモーション広告を非表示（Hide promotive ADs.）<br />● software.com###promo`_`aside|
|2011-06-20            |広告表示用ヘッダー部分を非表示（Hide an AD header.）<br />● gigazine.net###headertop|
|2011-06-20            |広告スクリプトをブロック（Block AD scripts.）<br />● /gads.$script|
|2011-06-20            |スクリプト・iframe 広告をブロック（Block script and iframe ADs used in gigazine.net .）<br />● `|``|`gigazine.asia`^`|
|2011-06-20            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`affbuzzads.com`^`<br />● /smart`_`ad/`*`<br />● ?ad`_`unit=|
|2011-06-20            |サードパーティのアフィリエイト広告をブロック（Block third-party affiliate ADs.）<br />● /aff.$third-party|
|2011-06-20            |サードパーティのポルノ系広告をブロック（Block third-party porno iframe ADs.）<br />● `|``|`direction-x.com`^`$third-party|
|2011-06-19            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`adsbro.com`^`<br />● `_`showads.|
|2011-06-17            |download.hr で表示される紛らわしい静的な外部リンクを非表示（Hide static external links used at download.hr NOTE that hotfile.com is [notorious](http://www.siteadvisor.com/sites/hotfile.com/msgpage).）<br />● download.hr##a[href`*`="mediaget.com/torrent.php?r="]<br />● download.hr##a[href`*`="hotfile.com/dl/"]<br />● download.hr###mediaget`_`box|
|2011-06-17            |サードパーティのオンラインギャンブルのポップアップ広告をブロック（Block third-party online gamble popups.）<br />● `|``|`eurogrand.com`^`$third-party<br />● /promoDisplay/`*`|
|2011-06-17            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`sharereactor.com`^`$third-party|
|2011-06-16            |mookie1.com に関係するサードパーティの広告生成スクリプトをブロック（Block third-party AD generators accessing to mookie1.com .）<br />● `|``|`ib-ibi.com`^`$third-party|
|2011-06-16            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`brilig.com`^`$third-party|
|2011-06-16            |サードパーティのトラッキング画像をブロック。特に yandeg.ru の[評判が悪い](http://safeweb.norton.com/report/show?url=yandeg.ru)（Block third-party tracking images, especially yandeg.ru has a [bad reputation](http://safeweb.norton.com/report/show?url=yandeg.ru) injecting iframes.）<br />● `|``|`ws.md`^`$third-party<br />● `|``|`yandeg.ru`^`$third-party|
|2011-06-16            |サードパーティの[悪名高い](http://www.siteadvisor.com/sites/mail.ru)ドメインとその別名ドメインへのリクエストをブロック（Block third-party requests to a [notorious](http://www.siteadvisor.com/sites/mail.ru) domain and its alias domain.）<br />● `|``|`mail.ru`^`$third-party<br />● `|``|`gde.ru`^`$third-party|
|2011-06-16            |サードパーティのアクセス解析をブロック（Block a third-party analytics.）<br />● `|``|`24log.ru`^`$third-party|
|2011-06-16            |フラッシュを使ったアクセス解析をブロック（Block Flash analytics.）<br />● `|``|`awaps.yandex.ru`^`|
|2011-06-16            |ポップアップ広告をブロック（Block popups.）<br />● `|``|`yandex.st`^`|
|2011-06-16            |トラッキング／アクセス解析のリクエストをブロック（Block requests used for tracking or analytics.）<br />● `|``|`clck.yandex.ru`^`|
|2011-06-15            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`rotaban.ru`^`$third-party|
|2011-06-15            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`adonweb.ru`^`$third-party<br />● `|``|`am11.ru`^`$third-party|
|2011-06-15            |広告目的で使用されている mail.ru の別名ドメインをブロック（Block third-party alias domains of mail.ru used for ADs.）<br />● `|``|`media-code.info`^`$third-party<br />● `|``|`mediarich.cc`^`$third-party<br />● `|``|`mediarich.ru`^`<br />● `|``|`mediarich.us`^`$third-party<br />● `|``|`mediarich.ws`^`$third-party<br />● `|``|`webrotator.net`^`|
|2011-06-14            |広告スクリプトをブロック（Block AD generators.）<br />● `|``|`gunggo.com`^`$third-party<br />● /show`_`ad.|
|2011-06-14            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`adperium.com`^`$third-party|
|2011-06-13            |サードパーティの URL にトラッキング・リファラー付き画像をブロック（Block third-party tracking image with referer URL in the src attribute.）<br />● `|``|`ademails.com`^`$third-party|
|2011-06-13            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`impresionesweb.com`^`$third-party<br />● /ad`_`tpl.|
|2011-06-10            |楽天の静的な広告を非表示（Hide static ADs reported via Issue Report.）<br />● rakuten.co.jp##`*`[id$="Esper"]<br />● rakuten.co.jp##`*`[id$="EsperHead"]<br />● rakuten.co.jp##`*`[id`*`="sponcer"]<br />● rakuten.co.jp##`*`[id`*`="Sponcer"]<br />● rakuten.co.jp##`*`[id^="sttl"]|
|2011-06-09            |サードパーティの[悪名高い](http://google.com/safebrowsing/diagnostic?site=my1.ru) ucoz.ru 別名ドメインをブロック（Block a third-party alias domain of ucoz.ru, which is so [notorious](http://google.com/safebrowsing/diagnostic?site=my1.ru).）<br />● `|``|`my1.ru`^`|
|2011-06-09            |サードパーティのポップアップ広告ナイで使われる Flash をブロック（Block third-party Flashes used inside popups.）<br />● `|``|`ucoz.ru`^`$third-party|
|2011-06-09            |サードパーティのポップアップ／アンダー広告と同一 IP の別名ドメインをブロック（Block third-party popups/unders and an alias domain sharing the same ip.）<br />● `|``|`popupclick.ru`^`$third-party<br />● `|``|`4allclick.ru`^`|
|2011-06-09            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`sitescout.com`^`$third-party|
|2011-06-09            |サードパーティのアクセス解析兼ジオロケーション付きトラッキングをブロック（Block third-party analytics and trackings including geolocation.）<br />● `|``|`demandbase.com`^`$third-party|
|2011-06-09            |トラッキングをブロック。加えて誤作動の内容に修正（Added a new tracking blocker and minor adjustments to avoid false positives.）<br />● `|``|`tracking.$third-party<br />● `|``|`track. -> `|``|`track.**$third-party**<br />● `|``|`tracker.**$domain=~cztorrent.net** -> `|``|`tracker.**$third-party**<br />● /tracking- -> /tracking-**$third-party**<br />● /tracking. -> /tracking.**$third-party**<br />● /tracking/`*` -> /tracking/`*`**$third-party**<br />● /tracking`_` -> /tracking`_`**$third-party**|
|2011-06-08            |kotaku.jp の記事までが遠くなるヘッダーを削除（Added kotaku.jp fat header eliminators reported by **@resubew** .）<br />● gizmodo.jp,lifehacker.jp##.entrybox -> gizmodo.jp, kotaku.jp,lifehacker.jp##.entrybox<br />● gizmodo.jp,lifehacker.jp##.headline -> gizmodo.jp, kotaku.jp,lifehacker.jp##.headline|
|2011-06-07            |サードパーティの iframe 広告をブロック（Blork third-party iframe ADs.）<br />● `|``|`yfum.com`^`<br />● /delivery/showid|
|2011-06-06            |検索キーワードを解析して再検索させようとするスクリプトをパラノイドフィルタでブロック（Block search keyword tapping for RE-search iframes with the **paranoid** filter.）<br />● /search`_`frame.$script|
|2011-06-05            |テキスト選択で勝手に発生する迷惑なイベントをパラノイドフィルタでブロック（Block selected text event hijacking with **paranoid** filter.）<br />● `|``|`so-net.ne.jp/`_`common/js/select`_`search.$script|
|2011-06-05            |誤作動を避けるためドメイン例外を追加（Added domain exception to avoid a false positive in the right column which has a class named "with-ads", reported via Issue Report.）<br />● ##`*`[class$="-ads"]:not(body):not(input) -> **~flickr.com**##`*`[class$="-ads"]:not(body):not(input)|
|2011-06-05            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`the-adult-company.com`^`$third-party|
|2011-06-05            |微調整（Minor adjustments [Reference](http://d.hatena.ne.jp/Falky/20090901/1251782496) in the paranoid filter.）<br />● `|``|`livedoor.jp/js/**blog`_`**search`_`frame.$script -> `|``|`livedoor.jp/js/**`*`**search`_`frame.$script|
|2011-06-04            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`secure-locked.com`^`$third-party|
|2011-06-04            |livejasmin の iframe 生成＋ポップアップ・スクリプトをブロック（Block a livejasmin iframe generator.）<br />● `|``|`pixhost.org/js/jquery`_`show$script|
|2011-06-04            |サードパーティのポルノ系広告をブロック（Block third-party prono iframe ADs.）<br />● `|``|`drowle.com`^`|
|2011-06-04            |id セレクタを class セレクタに変更（Changed id selectors into one class selector.）<br />● search.yahoo.co.jp##**#So2** , search.yahoo.co.jp##**#So3** -> search.yahoo.co.jp##**.ss**|
|2011-06-03            |不具合を避けるため否定条件を追加した（Added negative conditions to avoid false positives reported via Issue Report.）<br />● ##a[href`*`="`_`ads."] -> ##a[href`*`="`_`ads."]**:not([href`*`="/privacy"])**<br />● ~gendai.net,~nicovideo.jp##a[href`*`="/ads/"] -> ~gendai.net,~nicovideo.jp##a[href`*`="/ads/"]**:not([href`*`="/preference"])**|
|2011-06-03            |汎用非表示フィルタの不具合を避けるため否定条件を追加した（Added negative conditions to generic element hiding filters to avoid false positives :not(body) -> :not(body)**:not(input)**|
|2011-06-03            |バナー制御スクリプトをブロック（Block a banner-control script.）<br />● `|``|`fileserve.com/script/bannerTimer.$script|
|2011-06-02            |iframe 広告をブロック（Block iframe ADs.）<br />● `|``|`its-mo.com/stc/iframe/|
|2011-06-02            |非商用アフィリエイトをホワイトリストに追加（Added non-commercial affiliates to the whitelist, reported via Issue Report, by **@tanahata** .）<br />● @@`|``|`mozilla.org/affiliates/<br />● @@`|``|`mozilla.org`^`$elemhide<br />● @@`|``|`spreadfirefox.jp/affiliates/<br />● @@`|``|`spreadthunderbird.com/files/affiliates/<br />● @@`|``|`spreadthunderbird.com`^`$elemhide|
|2011-06-02            |汎用的過ぎた非表示フィルタをコメントアウト（Commented out too generic element hiding filter, reported via Issue Report, by **@tanahata** .）<br />● **!**##a[href`*`="affiliate"]|
|2011-06-01            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`optimizeadvert.biz`^`|
|2011-06-01            |アクセス解析をブロック（Block analytics.）<br />● `|``|`countomat.com`^`$third-party|
|2011-06-01            |omniture のタイポを含めブロック（Block omniture with typo.）<br />● /omuniture/`*`|
|2011-06-01            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`ventivmedia.com`^`$third-party|
|2011-06-01            |サードパーティのポルノ系広告をブロック（Block third-party prono iframe ADs.）<br />● `|``|`watchmygf.net`^`$third-party|
|2011-05-31            |サードパーティの広告リダイレクトをブロック（Block third-party AD redirections.）<br />● `|``|`free-porn-vidz.com`^`|
|2011-05-31            |誤作動を避けるためホワイトリストに追加（Added whitelist to avoid false positives, reported via Issue Report investigated by **@kabipantu** .）<br />● @@`|``|`yimg.jp/bdv/yahoo/javascript/gyao/clover.js|
|2011-05-31            |1x1 画像を使ったトラッキングをブロック（Block 1x1 image trackings.）<br />● `|``|`ybx.yahoo.co.jp`^`<br />● `|``|`rd.yahoo.co.jp`^`|
|2011-05-30            |サードパーティ広告で使われる imagespacemedia.com の別名ドメインをブロック（Block an alias domain of imagespacemedia.com used for third-party ADs.）<br />● `|``|`picadmedia.com`^`|
|2011-05-30            |誤作動を避けるためドメイン例外を追加（Added domain exception to avoid false positives reported via Issue Report.）<br />● `|``|`tracker. -> `|``|`tracker.$domain=~cztorrent.net|
|2011-05-30            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`toplist.cz`^`$third-party|
|2011-05-30            |cnet.com の誤作動を避けるためホワイトリストに追加（Added whitelist to avoid layout collapse reported via Issue Report.）<br />● @@`|``|`i.i.com.com/cnwk.1d/i/|
|2011-05-30            |サードパーティ広告と別名ドメインをブロック（Block third-party ADs and an alias domain.）<br />● `|``|`formatdynamics.com`^`$third-party<br />● `|``|`cleanprint.net`^`|
|2011-05-30            |トラッキングで使われる bluekai.com の別名ドメインをブロック（Block an alias domain of bluekai.com used for tracking.）<br />● `|``|`bkrtx.com`^`|
|2011-05-30            |広告をブロック（Block ADs.）<br />● `|``|`mads.cnet.com`^`|
|2011-05-30            |サードパーティの Facebook Connect をパラノイド・フィルタでブロック（Block third-party Facebook Connect with the **paranoid** filter.）<br />● `|``|`connect.facebook.com`^`$domain=~facebook.com|
|2011-05-29            |広告生成スクリプトをブロック（Block AD generators.）<br />● /inc`_`ad`_`|
|2011-05-29            |サードパーティの不可視 iframe をブロック（Block third-party invisible iframes.）<br />● `|``|`stocknavigator.ru`^`$third-party|
|2011-05-29            |下記変更をキャンセルした。無駄なスペースが発生するため（Rollbacked...because lifehacker.jp has too many AD-related classes starting "ad`_`".）<br />● ~collegehumor.com**,~lifehacker.jp**`#``#``*`[class`^`="ad`_`"]:not(body) -> ~collegehumor.com`#``#``*`[class`^`="ad`_`"]:not(body)|
|~~2011-05-29~~        |~~lifehacker.jp の各ページにおいて、タイトル文字が見難くなる問題を修正。弊害として無駄な空白スペースが残るが、これは Adblock Plus だけでは解決できない（Added a domain exception to avoid false positives reported via Issue Report supported by **@resubew** .）~~<br />● ~collegehumor.com`#``#``*`[class`^`="ad`_`"]:not(body) -> ~collegehumor.com,~lifehacker.jp`#``#``*`[class`^`="ad`_`"]:not(body)|
|2011-05-28            |スプラッシュ広告スクリプトをブロック（Block a splash AD script reported by **@resubew** .）<br />● `|``|`diamond.jp/common/js/welcome.$script|
|2011-05-28            |広告リンクを非表示＋小さな微調整（Hide AD links and a minor adjustment.）<br />● ##a[href`*`="&adptg`_`"]<br />● ##a[href`*`=".advg.jp/"] -> ##a[href`*`="**r**.advg.jp/"]|
|2011-05-28            |広告をブロック（Block ADs .）<br />● ?adpds`_`<br />● &adpds`_`|
|2011-05-28            |広告スクリプトをブロック（Block AD scripts.）<br />● `_`ad`_`loader.$script|
|2011-05-27            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`adnetxchange.com`^`|
|2011-05-27            |サードパーティのトラッキング・別名ドメイン・スクリプトをブロック（Block third-party tracking, its alias domain and its script.）<br />● `|``|`clickreport.com`^`$third-party<br />● `|``|`doogleonduty.com`^`<br />● /wmcaudit.$script|
|2011-05-27            |広告のリダイレクト・リンクを非表示（Hide AD redirection links.）<br />● hwinfo.com`#``#`a[href`*`="hwinfo.com/ref/"]|
|2011-05-27            |広告をブロック（Block ADs.）<br />● .adserver.|
|2011-05-27            |サードパーティのアクセス解析と広告の生成スクリプトをブロック（Block third-party AD and analytics generators.）<br />● `|``|`apmmedia.net$third-party`^`|
|2011-05-27            |サードパーティの広告生成スクリプトをブロック（Block third-party AD generators.）<br />● `|``|`adition.net`^`$third-party|
|2011-05-27            |サードパーティのアフィリエイト広告をブロック（Block third-party affiliates ADs.）<br />● `|``|`adsmarket.com`^`|
|2011-05-27            |アフィリエイトをブロック（Block affiliates.）<br />● &affiliateid=|
|2011-05-27            |サードパーティのアクセス解析とその別名ドメインをブロック（Blcok third-party analytics and alias domains.）<br />● `|``|`webstats.motigo.com`^`$third-party<br />● `|``|`webstats4u.com`^`<br />● `|``|`nedstatbasic.net`^`|
|2011-05-27            |URL 短縮サービスのようにリンクを自動で動的にリダイレクタに書き換え匿名化するスクリプトをブロック（Block [notorious](http://google.com/safebrowsing/diagnostic?site=anonym.to) a third-party link obscurer and an alias domain used as generator.）<br />● `|``|`anonym.to`^`$third-party<br />● `|``|`fliks.net`^`$third-party|
|2011-05-26            |PR を非表示（Hid PR posts.）<br />● gizmodo.jp,lifehacker.jp`#``#`.ad`_`premiumplan<br />● gizmodo.jp,lifehacker.jp`#``#`.date`_`header`_`premium<br />ギズモードとライフハッカーのフィルタを統合（Merged gizmode and lifehacker.）<br />● gizmodo.com,lifehacker.com`#``#``#`header<br />● gizmodo.jp,lifehacker.jp`#``#`.entrybox<br />● gizmodo.jp,lifehacker.jp`#``#`.headline<br />古くなった非表示フィルタを削除（Eliminated obsolete element hiding filters.）<br />● lifehacker.jp`#``#``#`ranking`_`key<br />● lifehacker.jp`#``#`.other`_`menu<br />● lifehacker.jp`#``#`[id`^`="randomSelect`_`"]<br />● lifehacker.jp`#``#`[class`^`="randomSelect`_`"]|
|2011-05-25            |iframe 広告をブロック（Block iframe ADs.）<br />● `|``|`s.xvideos.com`^`|
|2011-05-25            |悪名高いサードパーティのドメインをブロック（Block a third-party domain with [too bad reputations](http://google.com/safebrowsing/diagnostic?site=bigmir.net).）<br />● `|``|`bigmir.net`^`$third-party|
|2011-05-25            |悪名高いサードパーティのドメインをブロック（Block a third-party domain with [too bad reputations](http://www.mywot.com/en/scorecard/list.ru).）<br />● `|``|`list.ru`^`$third-party|
|2011-05-25            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`admitad.com`^`$third-party<br />● `|``|`goodadvert.ru`^`$third-party<br />● `|``|`zeusclicks.com`^`|
|2011-05-25            |Yahoo Mail でフォルダ変更に反応しなくなる問題に緊急対応（Temporarily added to whitelist to avoid failing to change folders in Yahoo Mail, reported via Issue Report and **@factorymark** .）<br />● @@`|``|`yimg.jp/bdv/yahoo/javascript/csc/`*`/lib2obf`_`b`*`.js|
|2011-05-25            |小さな微調整（Minor change.）<br />● `|``|`ad-v.jp**/**$third-party -> `|``|`ad-v.jp**`^`**$third-party|
|2011-05-25            |他の国にも対応できるよう微調整（Minor adjustment apt for other local countries.）<br />● `|``|`geo.yahoo.com`^` -> `|``|`geo.yahoo.co|
|2011-05-25            |ヘッダ部のバナー広告を非表示（Hide header banners.）<br />● yahoo.com,yahoo.co.jp`#``#``#`northbanner|
|2011-05-24            |サードパーティ広告をブロック（Block third-party ADs with [bad reputation](http://google.com/safebrowsing/diagnostic?site=fout.jp).）<br />● `|``|`fout.jp`^`$third-party|
|2011-05-24            |ビーコンをブロック(Block beacons.）<br />● -beacon-<br />● -beacons-<br />● .beacons-<br />● .beacons.<br />● .beacons/<br />● .beacons`_`|
|2011-05-23            |サードパーティで使われている Facebook のスクリプトをパラノイドフィルタでブロック（Block annoying third-party facebook scripts with **Paranoid** filter.）<br />● `|``|`fbcdn.net`^`$domain=~facebook.com|
|2011-05-23            |汎用化（Minor adjustment.）<br />● `|``|`picleet.com/njoks`_`picleet.$script -> `|``|`picleet.com/`*``_`picleet.$script|
|2011-05-23            |スプラッシュ iframe 広告をブロック（Block splash iframe ADs.）<br />● `|``|`picleet.com/njoks`_`picleet.$script|
|2011-05-23            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`trafficsway.com`^`|
|2011-05-21            |afterdownload.com の別名ドメインをブロック（Block alias domains of afterdownload.com .）<br />● `|``|`afdads.com`^`<br />● `|``|`foxadd.com`^`|
|2011-05-21            |サードパーティの 1x1 画像生成スクリプトをブロック（Block third-party 1x1 image generators used for tracking and analytics by cyberagent.co.jp.）<br />● `|``|`ca-mpr.jp`^`|
|2011-05-20            |静的なアフィリエイトリンクを非表示（Hide static affiliate links.）<br />● `#``#`a[href`*`="/aff.php?"]|
|2011-05-19            |意図的なタイポを含むスポンサー広告生成スクリプトをブロック（Block sponsor generators with intentional typo.）<br />● `_`sponser.<br />● `_`sponsor.<br />● `_`sponser1.<br />● `_`sponser2.<br />● `_`sponser3.<br />● `_`sponser4.<br />● `_`sponser5.<br />● `_`sponser6.<br />● `_`sponser7.<br />● `_`sponser8.<br />● `_`sponser9.|
|2011-05-19            |ポップアップ広告をブロック（Block popup ADs.）<br />● /window`_`pop.$script|
|2011-05-18            |iframe 広告をブロック（Block iframe ADs.）<br />● /adnetwork.|
|2011-05-18            |オプションを外した<br />● /adnetworks.**$script** -> /adnetworks.|
|2011-05-17            |クリック追跡や 1x1 画像スクリプトやポップアップ／アンダー広告をブロック（Block analytics including click tracking and 1x1 image generators and popups.）<br />● `|``|`atinternet.com`^`$third-party<br />● /xtcore.$script<br />● /xtclicks.$script|
|2011-05-17            |サードパーティ広告に使われる bpath.com の別名ドメインをブロック（Block alias domains of bpath.com used for third-party ADs.）<br />● `|``|`hyperpromote.com`^`|
|2011-05-17            |0x0 iframe／ポップアップ・アンダー 生成スクリプトをブロック（Block 0x0 iframe generators and popup/under AD script generators.）<br />● `|``|`widgeo.net`^`$third-party|
|2011-05-16            |サードパーティ広告をブロック（Block third-party ADs, reported by **@dullneko** .）<br />● `|``|`xt918.com`^`$third-party|
|2011-05-16            |サードパーティの広告スクリプトと iframe をブロック（Block third-party AD scripts and iframes, reported via Issue Report, supported with **@dullneko** .）<br />● `|``|`1133.cc`^`$third-party<br />● `|``|`jugao.com`^`$third-party|
|2011-05-15            |カスタム検索で使用されていたのでコメントアウトを解除（Eliminated a comment out. The filter is valid with google custom search.）<br />● **!** www.google.com,www.google.co.jp`#``#`.ra:not([class`*`="jb"]) -> www.google.com,www.google.co.jp`#``#`.ra:not([class`*`="jb"])|
|2011-05-15            |静的なアフィリエイトリンク／リダイレクトリンクを非表示（Hide static affiliate links and redirects.）<br />● `#``#`a[href`*`="/clink.php?"]<br />● `#``#`a[href`*`="/clk.php?"]|
|2011-05-14            |kino.to のオーバーレイ表示される ABP 画像をブロック（Block an ABP blocker? reported via Issue Report.）<br />● /adblock`_`plus.$domain=kino.to|
|2011-05-14            |静的なアフィリエイトリンクを非表示（Hide static affiliate links.）<br />● `#``#`a[href`*`="&AFFILIATE="]<br />● `#``#`a[href`*`="&affiliate="]|
|2011-05-14            |静的な広告リンクを非表示（Hide static AD links.）<br />● `#``#`a[href`*`="/clk.php?"]<br />● `#``#`a[href`*`="//refer.ccbill.com"]|
|2011-05-13            |アクセス解析をブロック（Block urchinS and beaconS used for analytics.）<br />● /urchin-<br />● /urchin.<br />● /urchin/`*`<br />● /urchin`_`<br />● .beacon-<br />● .beacon.<br />● .beacon/<br />● .beacon`_`|
|2011-05-12            |誤作動を避けるため例外ルール＝ホワイトリストを追加（Added an exception rule a.k.a white list to avoid false positives, reported via **Issue Report** .）<br />● @@`|``|`siteadvisor.com`^`$elemhide|
|2011-05-12            |トラッキング付きのリンクを非表示（Hide links with tracking.）<br />● toyokeizai.net`#``#`a[onClick`*`="pageTracker."]|
|2011-05-11            |adnologies.com の別名ドメインをブロック（Block an alias of adnologies.com .）<br />● `|``|`heias.com`^`|
|2011-05-11            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`plista.com`^`$third-party<br />● `|``|`adscale.de`^`$third-party<br />● `|``|`adition.com`^`$third-party|
|2011-05-11            |広告をブロック（Block ADs.）<br />● /getad-<br />● /getad.<br />● /getad/`*`<br />● /getad`_`<br />● /getads-<br />● /getads.<br />● /getads/`*`<br />● /getads`_`|
|2011-05-11            |サードパーティの iframe ポルノ系広告をブロック（Block third-party iframe porno ADs.）<br />● `|``|`tldadserv.com`^`$third-party|
|2011-05-11            |バナー広告をブロック（Block banner ADs.）<br />● &banner=|
|2011-05-11            |サードパーティのポップアップ広告をブロック（Block third-party popup ADs.）<br />● `|``|`eads.to`^`$third-party|
|2011-05-11            |liveundnackt.com の別名ドメインをブロック（Block an alias domain of liveundnackt.com .）<br />● `|``|`d03x2011.com`^`<br />● `|``|`liveundnackt.com`^`$third-party|
|2011-05-11            |atinternet.com の別名ドメインをブロック（Block an alias domain of atinternet.com .）<br />● `|``|`xiti.com`^`|
|2011-05-11            |ポップアンダー広告をブロック（Block PopUnders, which is also famaous as spammer.）<br />● `|``|`emv2.com`^`<br />● /popunder2-<br />● /popunder2.<br />● /popunder2/`*`<br />● /popunder2`_`|
|2011-05-11            |「/ping.php」のように使用される ClickInText.com の別名ドメインをブロック（Block an alias domain of ClickInText.com, used like /ping.php.）<br />● `|``|`apicit.net`^`|
|2011-05-11            |追跡をブロック（Block trackings.）<br />● `_`tracking-<br />● `_`tracking.<br />● `_`tracking/<br />● `_`tracking`_`<br />● /trackingAffilies.|
|2011-05-10            |スプラッシュ広告用スクリプトをブロック（Block splash AD scripts reported by **@resubew** .）<br />● `|``|`bloomberg.co.jp/jscommon/RBBJ.$script|
|2011-05-09            |アフィリエイトのリンクを非表示（Hide affiliate links.）<br />● `#``#`a[href`*`="?af`_`code="]<br />● `#``#`a[href`*`="?afrno="]<br />● `#``#`a[href`*`="?afc="]|
|2011-05-09            |広告をブロック（Block ADs.）<br />● /adfshow?|
|2011-05-09            |楽天のアフィリエイト広告をパラノイドフィルタで厳しくブロック（Block and hide affiliates with **paranoid** filter.）<br />● `|``|`afl.rakuten.co.jp`^`<br />● `#``#`a[href`*`=".afl.rakuten.co.jp/"]|
|2011-05-08            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`juiceadv.com`^`$third-party<br />● `|``|`tlvmedia.com`^`$third-party|
|2011-05-08            |サードパーティのライブチャットをパラノイドフィルタでブロック（Block [problematic](http://google.com/safebrowsing/diagnostic?site=shoutmix.com) third-party live chat with **paranoid** filter.）<br />● `|``|`shoutmix.com`^`$third-party|
|2011-05-08            |パラノイドフィルタで「オススメのライブ」を非表示（Hide meddlesome live PR in the side column with **paranoid** filter.）<br />● ustream.tv`#``#``#`FeaturedLiveBox|
|2011-05-07            |スライド動作が鬱陶しいチャンネルＰＲをパラノイドフィルタで非表示（Hide annoying channel PR sliders with **paranoid** filter, reported by **@resubew** .）<br />● ustream.tv`#``#``#`Takeover<br />● ustream.tv`#``#`.featuredContent|
|2011-05-07            |livejasmin 系ポップアップ広告をブロック（Block popup scripts opening notorious livejasmin.）<br />● `|``|`picleet.com/inter\_picleet.$script|
|2011-05-07            |サードパーティのポルノ系ライブチャット広告 streamate.com の生成スクリプトをブロック（Block third-party porno livechat scripts by streamate.com .）<br />● /smate.html$subdocument|
|2011-05-07            |ポップアップ広告をブロック（Block PopUnders reported by **@dullneko** .）<br />● -PopUnder`|`|
|2011-05-07            |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`ua.badongo.com`^`|
|2011-05-05            |リクルートメディアコミュニケーションズの別名ドメインを使ったサードパーティのトラッキング生成スクリプトをブロック（Block a third-party alias domain of r-rmc.jp generating scripts like google analytics and 1x1 images accessing to advertising.com for tracking, reported via **Issue Reporter** .）<br />● `|``|`cosaji.jp`^`$third-party|
|2011-05-04            |誤作動を避けるため例外ドメインを追加（Added exception to avoid false positives, repoted via Issue Report, solved by **@dullneko** .）<br />● ~login.mail.goo.ne.jp`#``#``#`ad -> **~id.dwmail.jp,**~login.mail.goo.ne.jp`#``#``#`ad|
|2011-05-04            |広告と1x1画像生成スクリプトをブロック。ちなみに apmebf.com のクッキーも使用（Block AD and 1x1 image generators, which use cookie by apmebf.com for tracking.）<br />● `|``|`foxnetworks.com`^`|
|2011-05-04            |悪名高い ValueClick.com の別名ドメインをブロック（Block a [notorious1](http://www.mywot.com/en/scorecard/apmebf.com) [notorious2](http://www.siteadvisor.com/sites/apmebf.com/msgpage) [notorious3](http://www.websecurityguard.com/detail.aspx?domain=apmebf.com&url=apmebf.com) alias domain of ValueClick.com .）<br />● `|``|`apmebf.com`^`|
|2011-05-03            |アマゾンで報告のあったガシー・レンカー・ジャパンのフラッシュ広告をブロック（Block and hide Flash ADs reported via Issue Reporter.）<br />● /marquee/`*`<br />● `#``#`.staticAd<br />● amazon.co.jp`#``#`.adNoOutline|
|2011-05-03            |微調整（Minor adjustment.）<br />● /ad/pr\_img/`*`<br />● toyokeizai.net`#``#``#`centerside > .pr -> toyokeizai.net`#``#`.pr|
|2011-05-02            |誤作動を避けるためコメントアウト（Commented out to avoid false positives reported via Issue Report, modified condition by **@dullneko** .）<br />● www.google.com,www.google.co.jp`#``#`.ra -> **!** www.google.com,www.google.co.jp`#``#`.ra**:not([class`*`="jb"])**|
|2011-05-02            |プロモーションを非表示（Hide a promotion box, reported by **@resubew** via Issue Reporter.）<br />● ustream.tv`#``#``#`AdFreePromo|
|2011-05-01            |誤動作？を避けるためドメイン例外を追加（Added a domain exception to an element hiding filter to avoid false positives.）<br />● ~gamespot.com`#``#``*`[class`*`="`_`ad`_`"]:not(body) -> ~gamespot.com**,~megaupload.com**`#``#``*`[class`*`="`_`ad`_`"]:not(body)|
|2011-05-01            |トラッキングで使われる navegg.com の別名ドメインをブロック（Block an alias domain used with navegg.com for tracking.）<br />● `|``|`navdmp.com`^`|
|2011-05-01            |ポップアップ広告やトラッキング生成を含むアフィリエイト広告ブロック（Block affiliate ADs including popup and tracking generators, reported by **[@dullneko](https://twitter.com/#!/dullneko/status/64552324672131072)** .）<br />● `|``|`afilio.com.br`^`|
|2011-05-01            |フラッシュでリダイレクト設定された広告をブロック（Block Flash redirector ADs.）<br />● ?clickTAG=|
|2011-05-01            |ポップアンダー広告をブロック（Block popunders.）<br />● /popunder-<br />● /popunder.<br />● /popunder/`*`<br />● /popunder`_`|
|2011-05-01            |サードパーティのアクセス制限スクリプトをブロック（Block third-party analytics by bluemetrix.com reported via **Issue Report** .）<br />● /bmv10f.$script|
|2011-04-28            |サードパーティのアマゾン「関連商品」ボックス広告を非表示（Hide Amazon AD blocks and minor adjustment.）<br />● bizmakoto.jp,itmedia.co.jp`#``#``#`amazon-item<br />● **techtarget.**itmedia.co.jp`#``#`.cmsBox -> **bizmakoto.jp,**itmedia.co.jp`#``#`.cmsBox|
|2011-04-28            |[評判の悪い](http://google.com/safebrowsing/diagnostic?site=begun.ru) サードパーティ広告をブロック（Block third-party [notorious](http://google.com/safebrowsing/diagnostic?site=begun.ru) ADs reported via **Issue Report** .）<br />● `|``|`begun.ru`^`$third-party|
|2011-04-27            |1x1 画像生成スクリプトをブロック（Block 1x1 image generators for analytics.）<br />● /p`_`code.$script|
|2011-04-27            |ポップアップ広告をブロック（Block popup ADs.）<br />● /toolbar/popup/`*`|
|2011-04-27            |誤作動を避けるため、オプションを追加（Added a third-party option to avoid false positives reported via **Issue Report** .）<br />● /analytics. -> /analytics.**$third-party**|
|2011-04-26            |誤作動を避けるため、ワイルドカードを排除（Minor adjustment to avoid false positives reported by **@tofukko** .）<br />● `|``|`ba`*`.shinobi.jp`^`$~image -> `|``|`ba1.shinobi.jp`^`$~image<br />● `|``|`bar`*`.shinobi.jp`^` -> `|``|`bar1.shinobi.jp`^`<br />● `|``|`ct`*`.shinobi.jp`^`$~image -> `|``|`ct1.shinobi.jp`^`$~image<br />● `|``|`ct`*`.shinobi.jp`^`$~image -> `|``|`ct2.shinobi.jp`^`$~image<br />● `|``|`vis`*`.shinobi.jp`^`$~image -> `|``|`vis1.shinobi.jp`^`$~image|
|2011-04-26            |バナー広告をブロック（Block AD banners.）<br />● /random`_`banner/`*`|
|2011-04-26            |Overture をブロック（Block Overture.）<br />● `_`overture-<br />● `_`overture.<br />● `_`overture/|
|2011-04-25            |アクセス解析をブロック（Block analytics. Thanx for submitting **Issue Report** .）<br />● `|``|`samurai.shinobi.jp`^`<br />● `|``|`analysis.shinobi.jp`^`<br />● `|``|`shinobi.jp/analyze/|
|2011-04-25            |広告をブロック（Block ADs.）<br />● /ad`_`view.<br />● /adserve-<br />● /adserve.<br />● /adserve`_`<br />● /adview-<br />● /adview/`*`<br />● /adview`_`|
|2011-04-24            |ポップアップ広告風 Thickbox をブロック（Block thickbox reported via Issue Reporter, filter by **@resubew** .）<br />● `|``|`groupon.jp/jb/javascript/lib/thickbox.$script|
|2011-04-24            |誤作動を避けるため、否定条件を追加（Added negative condition to avoid false positives reported via Issue Report.）<br />● ~foreignaffairs.com`#``#``*`[class`*`="-ad-"]:not(body) -> ~foreignaffairs.com`#``#``*`[class`*`="-ad-"]:not(body)**:not([class`*`="st-ad-"])**|
|2011-04-24            |サードパーティのビデオ広告をブロック（Block third-party Video ADs.）<br />● `|``|`adotube.com`^`$third-party|
|2011-04-21            |1.3.5 の最適化ルールに合わせ調整（Merged filters.）<br />● `|``|`**ad.**kau.li`^`$third-party , `|``|`**js.**kau.li`^`$third-party -> `|``|`kau.li`^`$third-party|
|2011-04-21            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`innity.com`^`$third-party|
|2011-04-21            |広告をブロック（Block ADs.）<br />● /byads/`*`|
|2011-04-20            |誤作動を避けるため、例外を追加（Added exceptions to avoid false positives, reported via Issue Reporter.）<br />● `#``#`a[href`*`="/ad-"] -> **~sharp.co.jp,~4sh.jp**`#``#`a[href`*`="/ad-"]|
|2011-04-20            |微調整（Minor adjustment.）<br />● `|``|`analyzer`*`.fc2.com/ana/ -> `|``|`analyzer`*`.fc2.com**`*`**/ana/|
|2011-04-19            |ドラッグイベント拡張スクリプトをパラノイドフィルタでブロック（Block third-party drag event interceptors with paranoid filter, reported by **nob**.）<br />● `|``|`apture.com`^`$third-party<br />● /apture.$script|
|2011-04-18            |誤作動を避けるため、例外を追加（Added exception to avoid false positives reported via Issue Report.）<br />● ~justin.tv,~mapion.co.jp,~rocketnews24.com##.ad -> **~used.realestate.yahoo.co.jp,**~justin.tv,~mapion.co.jp,~rocketnews24.com##.ad|
|2011-04-18            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`duga.jp`^`$third-party|
|2011-04-18            |サードパーティの広告生成スクリプトをブロック（Block third-party image AD generators.）<br />● `|``|`fukugan.com`^`$third-party|
|2011-04-17            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`filesonic.com/images/banners/|
|2011-04-17            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`gostats.com`^`$third-party|
|2011-04-17            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`mobilcom-debitel.de`^`|
|2011-04-17            |サードパーティの広告生成スクリプトをブロック（Block third-party AD generators.）<br />● `|``|`ppro.de`^`|
|2011-04-17            |サードパーティのアフィリエイトをブロック（Block third-party affiliates.）<br />● `|``|`belboon.com`^`$third-party<br />● `|``|`belboon.de`^`|
|2011-04-17            |サードパーティのギャンブル広告をブロック（Block third-party gambling ADs.）<br />● `|``|`mybet.com`^`$third-party|
|2011-04-17            |Flash を使ったトラッキングスクリプトをブロック（Block third-party annoying tracking scripts using flash.）<br />● `|``|`exchangecash.de`^`$third-party|
|2011-04-17            |trendcounter.com のリアルタイムアクセス解析生成スクリプトをブロック（Block third-party Real-Time Web Analytics generators by trendcounter.com .）<br />● `|``|`tcimg.com`^`|
|2011-04-17            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`binlayer.com`^`$third-party|
|2011-04-16            |サードパーティのポルノ系広告をブロック（Block thired-party porno ADs.）<br />● `|``|`porn99.net`^`$third-party|
|2011-04-16            |誤作動を避けるため、例外を追加（Commented out to avoid false positives.）<br />● `#``#`a[href`*`="//rd.rakuten.co.jp/s/?"] -> **!**`#``#`a[href`*`="//rd.rakuten.co.jp/s/?"]|
|2011-04-15            |広告をブロック（Block ADs.）<br />● /sponsors-<br />● /sponsors.<br />● /sponsors/`*`<br />● /sponsors`_`|
|2011-04-14            |PR リンクを非表示（Hide static PR links.）<br />● atmarkit.co.jp`#``#`a[href`*`="/ct.php?id="]|
|2011-04-13            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`propermediadeals.com`^`<br />● `|``|`rk.com`^`$third-party<br />● `|``|`netgy.com`^`$third-party<br />● `|``|`keyrun.cn`^`$third-party|
|2011-04-13            |バナー広告をブロック（Block G-Search banners.）<br />● `|``|`yimg.jp/images/news/newsSearch/|
|2011-04-13            |バナースクリプトをブロック（Block banner scripts reported by **@tanahata** .）<br />● `|``|`applelinkage.com/js/banner|
|2011-04-13            |バナースクリプトをブロック（Block banner scripts.）<br />● /js/banner.<br />● /js/banner/`*`|
|2011-04-13            |サードパーティの広告をブロック（Block third-party Russian ADs.）<br />● `|``|`icqadvert.org`^`$third-party<br />● `|``|`directadvert.ru`^`$third-party<br />● `|``|`houmekredit.ru`^`<br />● `|``|`rmbn.ru`^`$third-party<br />● `|``|`ultrapay.net`^`$third-party|
|2011-04-13            |誤作動を避けるため、否定条件を追加（Added exception to avoid false positives.）<br />● `#``#`a[href`*`="//ard.yahoo.co.jp"]:not([href`*`="//account."]):not([href`*`="//chiebukuro."]):not([href`*`="//disaster."]):not([href`*`="//emergency."]):not([href`*`="//help."]):not([href`*`="//login."]):not([href`*`="//setsuden."]):not([href`*`="//www.yahoo.co.jp"])<br />=> `#``#`a[href`*`="//ard.yahoo.co.jp"]:not([href`*`="//account."]):not([href`*`="//chiebukuro."]):not([href`*`="//disaster."]):not([href`*`="//emergency."]):not([href`*`="//help."]):not([href`*`="//login."]):not([href`*`="//setsuden."])**:not([href`*`="//weather.yahoo.co.jp"])**:not([href`*`="//www.yahoo.co.jp"])|
|2011-04-11            |「おすすめの商品」を非表示（Hide recommended products shown under the player.）<br />● ustream.tv`#``#`.channelContextAd|
|2011-04-09            |楽天のブロック条件を微調整（Adjusted for issue 19 (on Google Code) by **@tanahata** .）<br />● `|``|`afl.rakuten.co.jp**`^`$third-party** -> `|``|`afl.rakuten.co.jp**/hsb/**<br />● `#``#`a[href`*`=".afl.rakuten.co.jp/"] -> `#``#`a[href`*`=".afl.rakuten.co.jp/**hsc/**"]|
|2011-04-09            |アマゾンのウィジェットをブロック（Block Amazon Widget.）<br />● `|``|`ws.amazon.co.jp`^`$third-party|
|2011-04-09            |誤作動を避けるため、ホワイトリストに追加（Added whitelist to avoid false positives.）<br />● @@`|``|`code.google.com`^`$elemhide|
|2011-04-08            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`cszz.ru`^`|
|2011-04-08            |広告をブロック（Block generic ADs.）<br />● /adsystem.<br />● /iad.$script<br />● `_`clickforce`_`|
|2011-04-08            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`stickeraction.com`^`$third-party|
|2011-04-08            |非表示要素フィルタの[誤作動](http://easylist.adblockplus.org/blog/2011/04/03/mediawiki-headers-and-ids)を避けるためにホワイトリストに追加（Added to whitelist to avoid false positives.）<br />● @@`|``|`wikipedia.org`^`$elemhide|
|2011-04-07            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs [Google Safe Browsing](http://google.com/safebrowsing/diagnostic?site=harrenmedianetwork.com) .）<br />● `|``|`harrenmedianetwork.com`^`$third-party|
|2011-04-07            |サードパーティの iframe をブロック（Block third-party iframes [Google Safe Browsing](http://google.com/safebrowsing/diagnostic?site=imageshack.us) .）<br />● `|``|`imageshack.us`^`$third-party|
|2011-04-07            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`creafi-online-media.com`^`$third-party|
|2011-04-07            |ちょっとした調整（Minor adjustment.）<br />● /pixel.php? -> /pixel.$third-party<br />● /pixel?id= -> /pixel?$third-party|
|2011-04-07            |サードパーティの 1x1 画像を使ったビーコンをブロック（Block third-party 1x1 image beacons reported by **@resubew** .）<br />● `|``|`rides.ac`^`$third-party<br />● /beacon?|
|2011-04-07            |サードパーティ広告とトラッキングをブロック（Block third-party tracking and ADs reported by **@resubew** .）<br />● `|``|`unitag.jp`^`$third-party<br />● /mtag`_`$third-party|
|2011-04-06            |サードパーティのポップアップ広告をブロック（Block third-party popups.）<br />● `|``|`pubdirecte.com`^`$third-party|
|2011-04-06            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`luocbao.com/adv/<br />● `|``|`vietad.vn`^`$third-party<br />● `|``|`gambling-france.com`^`$third-party<br />● `|``|`affiliation-france.com`^`$third-party|
|2011-04-06            |サードパーティのポップアップスクリプトをブロック（Block third-party popup scripts.）<br />● `|``|`game8.vn`^`$third-party|
|2011-04-06            |サードパーティ広告スクリプトをブロック（Block third-party AD scripts.）<br />● `|``|`adnetwork.vn`^`|
|2011-04-06            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`hongfire.com/banner/|
|2011-04-06            |オンラインギャンブルサイトからの 1x1 画像をブロック（Block third-party 1x1 image from online gambling.）<br />● `|``|`primegrattage.com`^`$third-party|
|2011-04-05            |traders.co.jp がリニューアルしたため非表示要素フィルタを一旦削除|
|2011-04-05            |サードパーティのトラッキングと creatives.livejasmin.com を含むポップアップスクリプトをブロック（Block third-party trackings and popups including creatives.livejasmin.com .）<br />● `|``|`imagetwist.com`^`$third-party|
|2011-04-05            |サードパーティのポップアップ広告をブロック（Block third-party popups.）<br />● `|``|`kaktuz.com`^`$third-party|
|2011-04-05            |サードパーティ iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`datefree.com`^`$third-party<br />● `|``|`adsbookie.com`^`$third-party<br />● /navad/delivery.|
|2011-04-04            |誤作動を避けるため、フィルタを調整（Adjusted filter condition to avoid false positives reported by **@tanahata** .）<br />● `#``#`a[href`*`=".infoseek.co.jp/redirect?"] -> `#``#`a[href`*`=".infoseek.co.jp/redirect?**sv=**"]|
|2011-04-03            |adf.ly で使われているサードパーティ広告をブロック（Block third-party ADs found at adf.ly .）<br />● `|``|`dropdowndeals.com`^`$third-party<br />● `|``|`netaxle.com`^`$third-party<br />● `|``|`ewoss.net`^`$third-party<br />● `|``|`yontoo.com`^`$third-party|
|2011-04-02            |誤作動を避けるため、否定条件を追加（Added a negative condition to avoid false positives. Thankx **@kabipantu** and **@dullneko** for help.）<br />● `#``#`a[href`*`="//ard.yahoo.co.jp"]:not([href`*`="//account."]):not([href`*`="//chiebukuro."]):not([href`*`="//disaster."]):not([href`*`="//emergency."]):not([href`*`="//help."]):not([href`*`="//login."]):not([href`*`="//www.yahoo.co.jp"])<br />=><br />`#``#`a[href`*`="//ard.yahoo.co.jp"]:not([href`*`="//account."]):not([href`*`="//chiebukuro."]):not([href`*`="//disaster."]):not([href`*`="//emergency."]):not([href`*`="//help."]):not([href`*`="//login."])**:not([href`*`="//setsuden."])**:not([href`*`="//www.yahoo.co.jp"])|
|2011-04-02            |誤作動を避けるため例外を追加（Added an exception to avoid false positives.）<br />● `#``#`a[href`*`="&ad="] -> **~famitsu.com**`#``#`a[href`*`="&ad="]|
|2011-04-01            |ポップアップ／アンダー広告 wizard-traffic.com の別名ドメインをブロック（Block alias domains of wizard-traffic.com used for annoying popup/unders.）<br />● `|``|`wt-rotator.biz`^`<br />● `|``|`wb-rotator.com`^`<br />● `|``|`wt-rotator.com`^`<br />● `|``|`wts-rotator.com`^`|
|2011-04-01            |広告をブロック（Block ADs.）<br />● &noadult=<br />● /adv`_`out.|
|2011-04-01            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`pay-click.ru`^`$third-party|
|2011-04-01            |logicool.co.jp の誤作動に対処（Added exception to avoid false positives.）<br />● /webtrends.$domain=~logicool.co.jp|
|2011-04-01            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`brazzers.com`^`$third-party|
|2011-03-31            |誤検出を避けるためホワイトリストに追加（Added whitelist to avoid false positives.）<br />● @@/cnwk.1d/css/`*`|
|2011-03-31            |GeoLocation による位置特定を回避（Block geolocation.）<br />● `|``|`scour.com/services/getLocation/|
|2011-03-31            |サードパーティのオンラインサポートスクリプトをパラノイド・フィルタ購読でブロック（Block third-party annoying online customer-support scripts with the paranoid subscription.）<br />● `|``|`uservoice.com`^`$third-party|
|2011-03-31            |サードパーティのポップアップスクリプトをブロック（Block third-party popup scripts.）<br />● `|``|`wahoha.com`^`|
|2011-03-31            |サードパーティの広告生成スクリプトをブロック（Block third-party AD generators.）<br />● `|``|`jmg.com`^`$third-party|
|2011-03-31            |PR ボックスを非表示（Hide PR boxes.）<br />● atmarkit.co.jp`#``#``#`fyi-pickup<br />● atmarkit.co.jp`#``#`.fyi-box|
|2011-03-31            |アフィリエイトをブロック（Block affiliates.）<br />● `|``|`biglobe.ne.jp/affiliate/|
|2011-03-31            |1x1 画像生成スクリプトをブロック（Block 1x1 image generators reported by **@resubew** .）<br />● `|``|`facebook.com/ai.php?<br />サイドバーの広告をブロック（hide side ADs.）<br />● facebook.com`#``#`.fbEmu|
|2011-03-30            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`rmdown.com/pc1.$image|
|2011-03-30            |不具合を避けるためドメイン例外を追加（Added an exception to avoid false positives.）<br />● /adsense- -> /adsense-$domain=~google.com<br />● /adsense. -> /adsense.$domain=~google.com<br />● /adsense/`*` -> /adsense/`*`$domain=~google.com<br />● /adsense`_` -> /adsense`_`$domain=~google.com|
|2011-03-30            |アクセス解析とトラッキングをブロック（Block analytics and tracking scripts.）<br />● `|``|`widgets.amung.us/pro.$script<br />● `|``|`amung.us/pingjs/|
|2011-03-30            |意図しない誤作動を避けるため修正（False Positive in official mozilla.org orz）<br />/count.js<br />=><br />● /count.js`|`<br />● /count.js?|
|2011-03-29            |Google インスタントプレビューをパラノイド・フィルタで無効化（Disable annoying Google Instant Preview in the paranoid filter.）<br />● /webpagethumbnail?<br />● google.com`#``#``#`vspb<br />● google.co.jp`#``#``#`vspb<br />● google.com`#``#`.vspib<br />● google.co.jp`#``#`.vspib|
|2011-03-28            |グーグルのテキスト広告を非表示（Hide google text ADs.）<br />● `#``#`a[href`*`=".google.co.jp%2Faclk%3Fsa%3D"]<br />● `#``#`a[href`*`=".google.com%2Faclk%3Fsa%3D"]|
|2011-03-28            |ビデオ検索結果に表示される広告を非表示（Hide video search result ADs.）<br />● `#``#`.promoted-videos|
|2011-03-28            |パラノイド・フィルタで「Facebook で勧める」を非表示（Hide Adblock plus Recommend us on Facebook added in the **paranoid** filter.）<br />● browser,navigator,messenger,songbird,midbrowser,emusic,webrunner`#``#`.abp-recommendbutton|
|2011-03-28            |広告をブロック（Block ADs）<br />● `|``|`ads.|
|2011-03-27            |記事中央の迷惑なＰＲボックスを非表示（Hide annoying PR boxes in the middle of articles.）<br />● techtarget.itmedia.co.jp`#``#`.cmsBox|
|2011-03-26            |ABP 1.3.5 向けに整理（Consolidated for ABP 1.3.5. ）<br />● /ads/`*`<br />● /adsv/`*`<br />● /openx.<br />● /openx/`*`<br />● /openx`_`<br />● /ad.js<br />● /js.ng/`*`<br />● /js/ad/`*`<br />● /affiliate-$third-party<br />● /affiliate.$third-party<br />● /affiliate/`*`$third-party<br />● /affiliate`_`$third-party<br />● /click`_`count.<br />● /click`_`count/`*`<br />● .ca.html`|`<br />● /ad/af/bn/`*`<br />● /ads.$script,image|
|2011-03-26            |Adblock Plus 1.3.5 対応を開始（Started optimization for ABP 1.3.5）<br />● `[`Adblock Plus 1.2`]` -> `[`Adblock Plus 1.3`]`<br />● /ppvtrack -> /ppvtrack.<br />● ?`*`affid= -> &affid= , ?affid=<br />● ?`*`ad\_type= -> &ad\_type= , ?ad\_type= <br />● ?`*`referer=$image,script -> &referer=$image,script , ?referer=$image,script<br />● ?`*`trackid=$third-party -> &trackid=$third-party , ?trackid=$third-party<br />● ?`*`tracking=$third-party -> &tracking=$third-party , ?tracking=$third-party|
|2011-03-26            |サードパーティのブラジル系広告をブロック（Block third-party Brazilian ADs.）<br />● `|``|`boo-box.com`^`$third-party<br />● `|``|`navegg.com`^`$third-party|
|2011-03-26            |広告 iframe を非表示（Hide AD iframes.）<br />● kabumap.com##.KM`_`VERS`_`TABLEAREA > div:not([id](id.md)):not([class](class.md))|
|2011-03-25            |popunder.ru の別名ドメインをブロック（Block an alias of notorious popunder.ru .）<br />● `|``|`blehar.com`^`$third-party|
|2011-03-25            |ページ直書きの JavaScript で生成するバナー広告をブロック（Block banner ADs generated with inline JavaScripts.）<br />● `|``|`blogimg.jp/hamusoku-occult/imgs/`*`.gif|
|2011-03-25            |Adblock Plus 1.3.5 推奨書式に微調整（Minor adjustment for ABP 1.3.5 ref https://adblockplus.org/en/filters .）<br />● `*`$image,~image,donottrack -> `*`$donottrack,image,~image|
|2011-03-25            |iframe 生成スクリプトなどのサードパーティ・アフィリエイトをブロック（Block third-party affiliates including iframe generators.）<br />● `|``|`dismas.jp`^`$third-party|
|2011-03-25            |サードパーティの iframe  ポルノ系広告をブロック（Block third-party porno iframe ADs.）<br />● /ifr.htm?size=|
|2011-03-25            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`bus-t.com`^`$third-party|
|2011-03-24            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`traforet.ru`^`$third-party|
|2011-03-24            |悪名高い ucoz の別名ドメインをブロック（Block ucoz alias domains hosting malwares. ref http://google.com/safebrowsing/diagnostic?site=ucoz.ru http://www.siteadvisor.com/sites/ucoz.ru/msgpage http://google.com/safebrowsing/diagnostic?site=ucoz.com http://google.com/safebrowsing/diagnostic?site=ucoz.ua http://google.com/safebrowsing/diagnostic?site=ucoz.hu http://google.com/safebrowsing/diagnostic?site=ucoz.de .）<br />● `|``|`ucoz.ae`^`$third-party<br />● `|``|`ucoz.com`^`$third-party<br />● `|``|`ucoz.de`^`$third-party<br />● `|``|`ucoz.es`^`$third-party<br />● `|``|`ucoz.fr`^`$third-party<br />● `|``|`ucoz.hu`^`$third-party<br />● `|``|`ucoz.ua`^`$third-party|
|2011-03-24            |サードパーティ広告とマルウェアをブロック（Block third-party ADs and malwares ref http://safeweb.norton.com/report/show?url=adskape.ru .）<br />● `|``|`adskape.ru`^`$third-party|
|2011-03-24            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`trafficjunky.net`^`$third-party|
|2011-03-24            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`adxpansion.com`^`$third-party<br />● `|``|`hardsextubepremium.com`^`$third-party|
|2011-03-24            |サードパーティのポルノ系リダイレクト広告をブロック（Block third-party porno redirecting ADs.）<br />● `|``|`sascentral.com`^`|
|2011-03-22            |サードパーティの悪名高いスクリプトをブロック（Block third-party notorious scripts ref http://www.mywot.com/en/scorecard/platinumcode.net http://www.urlvoid.com/ .）<br />● `|``|`platinumcode.net`^`|
|2011-03-22            |バナー広告を含む広告をブロック（Block third-party ADs including banners.）<br />● `|``|`ngbn.net`^`$third-party|
|2011-03-22            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`yellowmedia.biz`^`$third-party|
|2011-03-22            |teasernet.com の別名ドメインをブロック（Block an alias of teasernet.com .）<br />● `|``|`affarity.com`^`|
|2011-03-22            |サードパーティのポルノ系広告スクリプトをブロック（Block third-party porno AD scripts ref http://google.com/safebrowsing/diagnostic?site=znews.su .）<br />● `|``|`znews.su`^`$third-party|
|2011-03-22            |サードパーティのトラフィック交換 iframe テキスト広告をブロック（Block third-party text AD iframes including links generated for traffic exchange.）<br />● `|``|`tlbn.org`^`$third-party|
|2011-03-22            |サードパーティの iframe ポルノ系アフィリエイト広告をブロック（Block third-party porno affiliate ADs using iframes.）<br />● `|``|`program3.com`^`$third-party|
|2011-03-21            |トラッキングが仕掛けられたリンクを非表示（Hide tracking links.）<br />● `#``#`a[href`*`="/traffic.php?c="]<br />● `#``#`a[href`*`="/track/traffic.php?"]|
|2011-03-20            |1x1 トラッキング画像をブロック（Block 1x1 image tracking.）<br />● /view.gif?<br />● /view.png?<br />● /views.gif?<br />● /views.png?|
|2011-03-20            |トラフィック画像をブロック（Block tracking pixels.）<br />● /pixel.php?|
|2011-03-20            |サードパーティのトラッキングをブロック（Block third-party tracking.）<br />● `|``|`naiadsystems.com`^`$third-party|
|2011-03-19            |Do-Not-Track ヘッダーを付加する特殊フィルタを追加（Added a special filter for Do-Not-Track Header used with ABP 1.3.5 .）<br />● `*`$image,~image,donottrack|
|2011-03-19            |サードパーティ広告とトラッキングクッキーをブロック（Block third-party ADs and trackings.）<br />● `|``|`88210212.com`^`|
|2011-03-19            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`tuigoo.com`^`$third-party|
|2011-03-19            |広告生成スクリプトをブロック（Block AD generators.）<br />● `|``|`cbjs.baidu.com`^`|
|2011-03-19            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`heroclick.cn`^`$third-party|
|2011-03-18            |サードパーティのトラフィック交換スクリプトをブロック（Block third-party traffic exchange scripts.）<br />● `|``|`nnlian.info`^`$third-party|
|2011-03-18            |広告をブロック（Block ADs.）<br />● /ad.php?id=|
|2011-03-18            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`365ip.info`^`$third-party|
|2011-03-18            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`xw11.com`^`$third-party|
|2011-03-18            |サードパーティのマルウェアをブロック（Block third-party malwares ref http://google.com/safebrowsing/diagnostic?site=dn888.com .）<br />● `|``|`dn888.com`^`|
|2011-03-18            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`unioncpm.com`^`$third-party|
|2011-03-18            |unionbig.com の別名ドメインを使ったサードパーティ広告をブロック（Blcok third-party ADs using an alias domain by unionbig.com ref http://google.com/safebrowsing/diagnostic?site=ubcpm.com .）<br />● `|``|`ubcpm.com`^`|
|2011-03-18            |サードパーティの広告をブロック（Block third-party ADs. ref http://google.com/safebrowsing/diagnostic?site=yiqiwin.com .）<br />● `|``|`yiqiwin.com`^`$third-party|
|2011-03-18            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● /log1.js|
|2011-03-18            |サードパーティの広告とマルウェアをブロック（Block third-party ADs and malwares. ref http://google.com/safebrowsing/diagnostic?site=wyunion.com .）<br />● `|``|`wyunion.com`^`$third-party|
|2011-03-18            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`tenoad.com`^`$third-party|
|2011-03-18            |サードパーティの広告、アクセス解析、マルウェアをブロック（Block third-party ADs, analytics and malwares. ref http://google.com/safebrowsing/diagnostic?site=6dad.com .）<br />● `|``|`6dad.com`^`$third-party|
|2011-03-18            |サードパーティの広告とマルウェアをブロック（Block third-party ADs and malwares. ref http://google.com/safebrowsing/diagnostic?site=kinwee.com .）<br />● `|``|`kinwee.com`^`$third-party|
|2011-03-18            |サードパーティのアクセス解析とマルウェアをブロック（Block third-party analytics and malware.）<br />● `|``|`linezing.com`^`$third-party|
|2011-03-18            |etracker.de の別名ドメインを使ったサードパーティアクセス解析をブロック（Block third-party analytics, which is an alias domain of etracker.de .）<br />● `|``|`etracker.com`^`|
|2011-03-18            |/do2icnk.js を使ったサードパーティ 0x0 iframe 生成スクリプトをブロック（Block third-party 0x0 iframe generators for tracking like /do2icnk.js .）<br />● /t2cn`_`ad.|
|2011-03-18            |広告をブロック（Block ADs.）<br />● /adclick.<br />● /adshow.<br />● /adtrack.|
|2011-03-18            |ポップアップ広告をブロック（Block popup generators.）<br />● /popwin`_`|
|2011-03-18            |サードパーティの 0x0 iframe 生成スクリプトとトラッキングをブロック（Block third-party 0x0 iframe generators and tracking cookies.）<br />● `|``|`8cnd.com`^`$third-party<br />● /do2icnk.|
|2011-03-18            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`adhai.com`^`$third-party|
|2011-03-18            |PR関連で誤作動を起こしていたフィルタをコメントアウト（Commented out a false positive filter, reported by **@tanahata** .）<br />● **! ~capote.posterous.com**`#``#`a[href`*`="-pr-"]|
|2011-03-18            |非表示要素フィルタの例外条件を追加（Added exception to the existing element hiding filter.）<br />● `#``#`a[href`*`="//ard.yahoo.co.jp"]:not([href`*`="//account."]):not([href`*`="//chiebukuro."]):not([href`*`="//disaster."]):not([href`*`="//help."]):not([href`*`="//login."]):not([href`*`="//www.yahoo.co.jp"])<br /> -> <br />`#``#`a[href`*`="//ard.yahoo.co.jp"]:not([href`*`="//account."]):not([href`*`="//chiebukuro."]):not([href`*`="//disaster."])**:not([href`*`="//emergency."])**:not([href`*`="//help."]):not([href`*`="//login."]):not([href`*`="//www.yahoo.co.jp"])|
|2011-03-17            |サードパーティのポップアップ広告をブロック（Block third-party annoying popups.）<br />● `|``|`cbox.ws/$third-party|
|2011-03-16            |~~広告をブロック（Block ADs.）~~<br />● /promos/random`_`|
|2011-03-15            |サードパーティの iframe 広告をブロック（Block third-party iframe porno ADs.）<br />● `|``|`aebn.net`^`$third-party|
|2011-03-15            |広告をブロック（Block ADs.）<br />● /adspace/`*`<br />● /ads.php?<br />● `_`ads.htm|
|2011-03-15            |サードパーティのポルノ系 iframe 広告をブロック（Block third-party porno iframe ADs.）<br />● `|``|`otherprofit.com`^`|
|2011-03-15            |誤作動を避けるため、パラノイド・フィルタに移動（Moved to the paranoid filter to avoid minor false positives.）<br />● /generate`_`204<br />● /gen`_`204$domain=~maps.google.co.jp|~maps.google.com -> /gen`_`204$domain=~maps.google.co.jp|~maps.google.com**|~maps.google.com.au**|
|2011-03-15            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`51yes.com`^`$third-party|
|2011-03-15            |サードパーティのポップアップや 1x1 または 0x0 のような広告をブロック（Block third-party ADs like popups, 1x1 or 0x0 objects.）<br />● `|``|`37see.com`^`$third-party|
|2011-03-15            |baidu.com の広告とアクセス解析をブロック（Block ADs and analytics.）<br />● `|``|`cb.baidu.com`^`<br />● `|``|`cpro.baidu.com`^`<br />● `|``|`eclick.baidu.com`^`|
|2011-03-15            |Web ページ埋め込み型テキスト広告を非表示（Hide inline text ADs.）<br />● weblio.jp`#``#`.adHIWrp<br />● `#``#`a[href`*`="//adrd.weblio.jp"]|
|2011-03-14            |サードパーティのポルノ系広告をブロック（Block third-party prono ADs.）<br />● `|``|`streamate.com`^`$third-party|
|2011-03-13            |誤動作を避けるためにドメイン例外を追加（Added an domain exception to the element hiding filter to avoid false positives.）<br />● `#``#``*`[id$="-ads"]:not(body) -> **~mobile01.com**`#``#``*`[id$="-ads"]:not(body)|
|2011-03-13            |誤作動を避ける為の微調整（Adjusted to avoid false positive.）<br />● yahoo.co.jp`#``#`div[class`^`="ad"] -> yahoo.co.jp`#``#`div[class`^`="ad"]**:not([class`^`="add"])**|
|2011-03-13            |iframe 広告をブロック（Block iframe ADs.）<br />● `|``|`so-net.ne.jp/advertisement|
|2011-03-11            |トラッキング用 1x1 画像生成スクリプトをブロック（Block 1x1 tracking image generators.）<br />● `|``|`mobylog.jp`^`$third-party|
|2011-03-11            |バナー広告をブロック（Block AD banners.）<br />● /images/lansweeper.$image<br />● /images/SE2Banner.$image|
|2011-03-10            |サードパーティの iframe 広告生成スクリプトをブロック（Block third-party AD generators like iframes.）<br />● /sites/richscripts/`*`|
|2011-03-10            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`clickotmedia.com`^`$third-party|
|2011-03-10            |広告を非表示（Hide ADs.）<br />● `#``#``#`ad`_`container|
|2011-03-10            |広告やトラッキングを生成するスクリプト等をブロック（Block AD and tracking generators, reported by **@resubew** .）<br />● `|``|`reuters.com/resources/js/adFrequencyCapping.<br />● `|``|`reuters.com/resources/js/dart.<br />● `|``|`reuters.com/resources/js/introMessageRedirect.<br />● `|``|`reuters.com/resources/media/global/ads/|
|2011-03-10            |サードパーティとして使われる、広告会社 nextperformance.com の別名ドメインをブロック（Block a third-party alias domain of nextperformance.com as an AD company.）<br />● `|``|`nxtck.com`^`|
|2011-03-10            |サードパーティの広告・ポップアンダー・トラッキング生成スクリプトをブロック（Block third-party AD, popunder and tracking generators.）<br />● `|``|`gestionpub.com`^`$third-party|
|2011-03-10            |Omniture のコンバージョン測定スクリプトをブロック（Adjusted Omniture conversion tracking scripts.）<br />● `|``|`marketingsolutions.yahoo.com`^`**$third-party** -> `|``|`**wa.**marketingsolutions.yahoo.com`^`|
|2011-03-10            |広告をブロック（Block ADs.）<br />● `|``|`megaupload.com/js/onhover.<br />● `|``|`megaupload.com/mc.php? -> `|``|`megaupload.com/mc.|
|2011-03-10            |バナー広告をブロック（Block banner ADs.）<br />● /side`_`bnn.<br />● /side`_`bnn1.<br />● /side`_`bnn2.<br />● /top`_`bnn.|
|2011-03-09            |サードパーティのポップアップをブロック（Block third-party popup scirpts.）<br />● `|``|`loveplanet.ru`^`$third-party|
|2011-03-09            |サードパーティのポルノ系バナーをブロック（Block third-party porno banners.）<br />● `|``|`dosugcz.in`^`|
|2011-03-09            |サードパーティの不正に使用されているバナーのリダイレクタをブロック（Block third-party abusive banner redirections to regionlove.ru .）<br />● `|``|`count.rbc.ru`^`$third-party|
|2011-03-09            |サードパーティのポップアップ広告をブロック（Block third-party popups.）<br />● `|``|`goallurl.ru`^`|
|2011-03-09            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`hotlog.ru`^`$third-party|
|2011-03-09            |サードパーティのトラッキングとポルノ系バナーをブロック（Block third-party trackings and porno banner images.）<br />● `|``|`teasernet.com`^`|
|2011-03-09            |非表示要素フィルタの条件を調整（Adjusted element hiding conditions.）<br />● **~chiebukuro.yahoo.co.jp**##a[href`*`="//ard.yahoo.co.jp"]:not([href`*`="//disaster."])<br /> -> ##a[href`*`="//ard.yahoo.co.jp"]**:not([href`*`="//account."]):not([href`*`="//chiebukuro."])**:not([href`*`="//disaster."])**:not([href`*`="//help."]):not([href`*`="//login."]):not([href`*`="//www.yahoo.co.jp"])**|
|2011-03-09            |誤作動を避けるために例外条件を追加（Added exception to aovid false positives.）<br />● ~chiebukuro.yahoo.co.jp##a[href`*`="//ard.yahoo.co.jp"] -> ~chiebukuro.yahoo.co.jp##a[href`*`="//ard.yahoo.co.jp"]**:not([href`*`="//disaster."])**|
|2011-03-09            |マルウェア配布ドメイン兼 teasernet.com を使った 0x0 iframe 生成スクリプトをブロック（Block a [notorious](http://www.mywot.com/en/scorecard/bannuncio.com) third-party malware distributor and 0x0 tracking iframe generator used with teasernet.com .）<br />● `|``|`bannuncio.com`^`|
|2011-03-09            |サードパーティの悪名高い広告をブロック（Block third-party notorious([1](http://www.urlvoid.com/scan/popunder.ru) [2](http://safeweb.norton.com/report/show?url=popunder.ru)) ADs.）<br />● `|``|`popunder.ru`^`$third-party|
|2011-03-08            |不具合を避けるため例外ドメインを追加（Added exceptional domains to avoid false positives.）<br />● /gen`_`204 -> /gen`_`204**$domein=~maps.google.co.jp`|`~maps.google.com**|
|2011-03-08            |アフィリエイトをブロック（Block affiliates.）<br />● `|``|`shareasale.com`^`$third-party<br />● `#``#`a[href`*`="&afftrack="]<br />● `#``#`a[href`*`="shareasale.com/r."]|
|2011-03-07            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`babelzilla.org/`*`/addonfox-<br />● `|``|`babelzilla.org/`*`/addonfox`_`|
|2011-03-07            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`bubblestat.com`^`$third-party|
|2011-03-07            |楽天へのリダイレクトをブロック（Hide redirections to rakuten.）<br />● `#``#`a[href`*`="infoseek.co.jp/redirect?"]|
|2011-03-07            |サードパーティの広告付きアクセス解析をブロック（Block third-party analytics with ADs.）<br />● `|``|`itgear.jp`^`$third-party|
|2011-03-07            |誤作動していたフィルタをコメントアウト（Commented out a false positive filter.）<br />● ~~`#``#`a[href`*`="/splash/"]~~|
|2011-03-07            |広告をブロック（Block ADs.）<br />● `|``|`red.st-hatena.com`^`|
|2011-03-07            |フィルタの微調整（Adjusnted hatena blockers.）<br />● `|``|`red.hatena.ne.jp**/ad** -> `|``|`red.hatena.ne.jp**`^`**<br />● `|``|`red3.hatena.ne.jp**/ad** -> `|``|`red3.hatena.ne.jp**`^`**|
|2011-03-07            |誤作動を避けるため、例外を追加（Added exception to avoid a false positive, reported by **bland** .）<br />● `#``#``*`[class`^`="ad`_`"]:not(body) -> **~collegehumor.com**`#``#``*`[class`^`="ad`_`"]:not(body)|
|2011-03-06            |広告をブロック（Block ADs.）<br />● /ad/click.<br />● /ad/index.|
|2011-03-06            |マルウェア配布関連ドメインをブロック（Block malware domains.）<br />● `|``|`funwebproducts.com`^`<br />● `|``|`imgfarm.com`^`<br />● `|``|`mywebsearch.com`^`<br />● `|``|`popularscreensavers.com`^`|
|2011-03-06            |広告キャンペーンのトラッキング用リンクを非表示（Hide tracking links used with AD campaigns.）<br />● `#``#`a[href`*`="//kvors.com/click/?"]|
|2011-03-05            |最適化（Minor performance optimization.）<br />atmarkit.co.jp`#``#``*`[id`^`="rrec"]:not(body) =><br />● atmarkit.co.jp`#``#``#`rrec<br />● atmarkit.co.jp`#``#``#`rrec2|
|2011-03-05            |spylog.com の兄弟サイトをブロック（Block a brother web site of spylog.com used for 1x1 image tracking.）<br />● `|``|`spylog.ru`^`|
|2011-03-05            |iframe 広告をブロック（Block iframe ADs.）<br />● /abnl/?begun=|
|2011-03-05            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`liverail.com`^`$third-party<br />● `|``|`supersonicads.com`^`$third-party|
|2011-03-05            |サードパーティの広告リダイレクトをブロック（Block third-party AD redirections.）<br />● /r.poptracking?|
|2011-03-05            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`loading321.com`^`|
|2011-03-05            |サードパーティのオンライン・ギャンブル広告をブロック（Block third-party online gambling ADs.）<br />● `|``|`pgmediaserve.com`^`|
|2011-03-05            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`xvideoslive.com`^`$third-party|
|2011-03-05            |iframe 広告等をブロック（Block ADs like iframes.）<br />● &ad`_`id=<br />● &ad`_`size=|
|2011-03-05            |vibrantmedia.com のテキスト広告とトラッキング生成スクリプトをブロック（Block text AD and tracking generators by vibrantmedia.com .）<br />● /intellitxt/`*`|
|2011-03-05            |広告バナーをブロック（Block AD banners.）<br />● `|``|`carview.co.jp/`*``_`super`_`banner.|
|2011-03-05            |サードパーティの追跡・レコメンデーション・リンク生成で使われる、silveregg.co.jp の別名ドメイン silveregg.net をブロック（Block a third-party tracking and link-generator alias domain used by silveregg.co.jp . Thanx for investigation, **@resubew** ）<br />● `|``|`silveregg.net`^`$third-party|
|2011-03-04            |サードパーティ iframe 広告生成スクリプト等で使われる特定のパスをブロック（Block third-party AD generators like iframes, using specific path.）<br />● /hserver/`*`|
|2011-03-04            |impact-ad.jp が使うサードパーティの広告スクリプトをブロック（Block third-party AD scripts by impact-ad.jp .）<br />● /tirjs2.$script|
|2011-03-04            |広告をブロック（Block ADs.）<br />● `|``|`cwps.carview.co.jp`^`|
|2011-03-04            |Adblock Plus 1.3.5 に向け最適化（Optimization for ABP 1.3.5.）<br />`|``|`/openx -> <br />● `|``|`/openx-<br />● `|``|`/openx.<br />● `|``|`/openx/`*`<br />● `|``|`/openx`_`|
|2011-03-03            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● /ads-iframe-|
|2011-03-03            |サードパーティのポルノ系広告をブロック（Block third-party porn ADs.）<br />● `|``|`xvideos.com`^`$third-party , `|``|`star-advertising.com`^`|
|2011-03-03            |サードパーティのポルノ系 iframe 広告をブロック（Block third-party porn iframe ADs.）<br />● `|``|`lucastadvertising.com`^`|
|2011-03-03            |サードパーティのギャンブル広告をブロック（Block third-party gamble ADs.）<br />● `|``|`iivt.com`^`|
|2011-03-03            |Omniture の SiteCatalyst パラノイド・フィルタでブロック（Block SiteCatalyst by Omniture with **paranoid** filters.）<br />● /s`_`code.intl.$script<br />パラノイド・フィルタに移動（Moved to **paraonid** .）<br />● /s`_`code`_``*`.$script|
|2011-03-03            |twitter.com で使われているトラッキング・リクエストをブロック（Block tracking requests used at twitter.com.）<br />● `|``|`scribe.twitter.com`^`<br />● /promoted\_content/`*`|
|2011-03-03            |広告ユーザーを非表示（Hide promoted users.）<br />● twitter.com`#``#`.promoted-account|
|2011-03-02            |ＳＥＯで検索上位に表示されることの多い、独自ダウンローダー同梱ソフト配布サイトをブロック（Hide suspicious SEO site like brothersoft.） [窓の杜の記事](http://www.forest.impress.co.jp/docs/news/20110302_430339.html)、[参考１](https://twitter.com/#!/abp_jp/status/40814940977758208)、[参考２](https://twitter.com/#!/abp_jp/status/40815485675241472)、[参考３](https://twitter.com/#!/abp_jp/status/41209659285176320)<br />● `#``#`a[href`*`=".softonic.jp/"]|
|2011-03-02            |サードパーティのトラッキングをブロック（Block third-party tracking generators, reported by **@resubew** .）<br />● `|``|`eco-tag.jp`^`|
|2011-03-02            |サードパーティのポルノ系アフィリエイトをブロック（Block third-party porno affiliates.）<br />● `|``|`smspartnerprogramm.com`^`$third-party|
|2011-03-02            |サードパーティの広告をブロック（Block thid-party ADs by eskalad.net.）<br />● `|``|`ad-mastering.net`^`|
|2011-03-02            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● ?`*`trackid=$third-party<br />● ?`*`tracking= -> ?`*`tracking=**$third-party**|
|2011-03-02            |サードパーティの 1x1 画像生成スクリプトをブロック（Block third-party 1x1 image generators.）<br />● `|``|`countby.com`^`|
|2011-03-02            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`neolabs.kz`^`$third-party|
|2011-03-02            |サードパーティのトラッキングをブロック（Block third-party trackings.）<br />● `|``|`zero.kz/|
|2011-03-02            |[悪名高い](http://www.siteadvisor.com/sites/nsimg.net) サードパーティのポルノ・ライブウェブカメラ配信の中心となるドメインをブロック（Block a [notorious](http://www.siteadvisor.com/sites/nsimg.net) third-party porno live webcam source by flyingcroc.net, which is distribution center of many cloned web sites.）<br />● `|``|`nsimg.net`^`|
|2011-03-02            |Omniture の別名ドメインをブロック（Block an alias domain of Omniture.）<br />● `|``|`offermatica.com`^`|
|2011-03-01            |japan.cnet.com と japan.zdnet.com の非表示要素フィルタを調整（Adjusted Element Hiding filters for japan.cnet.com and japan.zdnet.com .）<br />● japan.cnet.com,japan.zdnet.com`#``#`a[href`*`="//japan.zdnet.com/extra/"]<br />● japan.cnet.com,japan.zdnet.com`#``#`.tieup`_`box<br />● japan.cnet.com,japan.zdnet.com`#``#`.tieup`_`list`_`box<br />● japan.cnet.com`#``#`.tieup -> japan.cnet.com**,japan.zdnet.com**`#``#`.tieup<br />● ~~`~`japan.cnet.com,`~`japan.zdnet.com,~~`~`pc-zero.jp`#``#``*`[id`^`="ad`_`"]:not(body) -> `~`pc-zero.jp`#``#``*`[id`^`="ad`_`"]:not(body)<br />● ~~japan.cnet.com`#``#``#`top`_`recommend~~<br />● ~~japan.cnet.com`#``#`.menu`_`recruit~~<br />● ~~japan.cnet.com`#``#`div[class`^`="block`_`large`_`top"]~~<br />● ~~japan.zdnet.com`#``#``#`ad`_`smartlink~~<br />● ~~japan.zdnet.com`#``#`div.ad`_`smartlink~~|
|2011-03-01            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`esdizi.com`^`|
|2011-03-01            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`drmcmm.baidu.com`^`|
|2011-03-01            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`doublepimp.com`^`$third-party|
|2011-03-01            |広告をブロック。いくつかのフィルタは将来の最適化対応のため一時的にコメントアウト（Block ADs. Some of them are temporarily disabled for future optimization.）<br />● `|``|`biz/ads/<br />● ! `|``|`cc/ads/<br />● `|``|`com/ads/<br />● ! `|``|`fm/ads/<br />● `|``|`info/ads/<br />● ! `|``|`jp/ads/<br />● `|``|`net/ads/|
|2011-03-01            |サードパーティの広告をブロック。focus-marketing.net は sparkstudios.com の別名ドメイン（Block third-party ADs. focus-marketing.net is an alias of sparkstudios.com.）<br />● `|``|`sparkstudios.com`^`$third-party<br />● `|``|`focus-marketing.net`^`$third-party|
|2011-03-01            |[悪名高い](http://www.mywot.com/en/scorecard/eads.to) サードパーティ広告をブロック（Block third-party [notorious](http://www.mywot.com/en/scorecard/eads.to)ADs.）<br />● `|``|`eads.to/$third-party|
|2011-03-01            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`kliknik.com`^`$third-party|
|2011-03-01            |サードパーティの埋め込みビデオ用広告をブロック（Block third-party ADs for embedded videos.）<br />● `|``|`captainad.com`^`$third-party|
|2011-03-01            |サードパーティでフラッシュ等の広告をブロック（Block third-party ADs including Flash.）<br />● `|``|`coadvertise.com`^`$third-party|
|2011-03-01            |サードパーティで iframe を使ったオーバーレイ表示されるポルノ広告をブロック（Block third-party porno iframe overlays.）<br />● `|``|`visit-x.net`^`$third-party|
|2011-02-28            |サードパーティの iframe 広告をブロック（Block third-party iframe ADs.）<br />● `|``|`yieldads.com`^`$third-party|
|2011-02-28            |サードパーティのアクセス解析 1x1 iframe 生成スクリプトをブロック（Block third-party 1x1 iframe generators for analytics.）<br />● `|``|`brandreachsys.com`^`$third-party|
|2011-02-28            |iframe バナー広告をブロック（Block iframe Banner ADs.）<br />● `_`iframeBanner`_`|
|2011-02-28            |サードパーティの調査・データ収集会社へのリクエストをブロック（Block third-party requests to Survey and Data-collection company.）<br />● `|``|`researchresults.com`^`$third-party|
|2011-02-28            |dynamiclogic.com によるサードパーティのトラッキング用ドメインをブロック。questionmarket.com は兄弟サイト。safecount.net は dynamiclogic.com に直接繋がらないようにする為のデコイ？（Block third-party tracking alias domain used for ADs by dynamiclogic.com via safecount.net . questionmarket.com is a brother domain.）<br />● `|``|`dl-rms.com`^`$third-party<br />● `|``|`dlqm.net`^`$third-party|
|2011-02-27            |カタツムリ対策（Adjusted for optimization.）<br />● `|``|`0pb.org`^` -> `|``|`0pb.org**/**<br />● `|``|`am10.ru`^`$third-party -> `|``|`am10.ru**/**$third-party<br />● `|``|`glam.jp`^`$third-party -> `|``|`glam.jp**/**$third-party<br />● `|``|`kiev.ua`^`$third-party -> `|``|`kiev.ua**/**$third-party<br />● `|``|`tjq.com`^`$third-party -> `|``|`tjq.com**/**$third-party<br />● /imgs/banner/$third-party -> /imgs/banner/**`*`**$third-party|
|2011-02-27            |photobucket.com を例外に追加（Added exception for photobucket.com to avoid false positives.）<br />● `#``#`.headerAd -> **~photobucket.com**`#``#`.headerAd|
|2011-02-27            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`shendu.cc`^`$third-party<br />● `|``|`tjq.com`^`$third-party|
|2011-02-27            |criteo.com のサードパーティ別名ドメインをブロック（Block a third-party alias domain of criteo.com used for re-targeting AD and tracking.）<br />● `|``|`criteo.net`^`|
|2011-02-27            |savvis.com によるアクセス解析をブロック（Block analytics by savvis.com.）<br />● `|``|`celebros-analytics.com`^`|
|2011-02-27            |trustclick.ne.jp の別名ドメインで、サードパーティのトラッキング用 0x0 画像生成スクリプトをブロック（Block tracking 0x0 image generators, whose domain is used as alias of trustclick.ne.jp, reported by **@resubew** .）<br />● `|``|`trustadnetwork.net`^`|
|2011-02-27            |リアルタイム検索のトップに表示される広告ボックスを非表示（Hide an AD box shown at the top of realtime search results.）<br />● www.google.com,www.google.co.jp`#``#``#`rtpl|
|2011-02-26            |売買するためにユーザーデータを収集している bluekai.com の 1x1 画像等をブロック（Block 1x1 image, which seems that they are collecting user data for their marketplace.）<br />● `|``|`bluekai.com`^`$third-party|
|2011-02-26            |誤作動を避けるため、非表示フィルタの例外を追加（Add an exception to avoid false positives.）<br />● `#``#``*`[id`*`="sponsor"]:not(body) -> **~accuweather.com**`#``#``*`[id`*`="sponsor"]:not(body)|
|2011-02-26            |誤作動しているフィルタをコメントアウト（Commented out a false positive.）<br />● ~~bizmakoto.jp,itmedia.co.jp`#``#``#`red~~|
|2011-02-26            |~~Google リアルタイム検索の検索結果トップに表示される広告ボックス生成スクリプトをブロック（Block top AD box generators used in google realtime search.）~~<br />● `|``|`google.co`*`/realtimepts?|
|2011-02-26            |広告をブロック（Block ADs.）<br />● `|``|`cc/ad.js<br />● `|``|`cc/adsv/<br />● `|``|`cc/js.ng/<br />● `|``|`cc/js/ad/<br />● `|``|`cc/openx<br />● `|``|`fm/ad.js<br />● `|``|`fm/adsv/<br />● `|``|`fm/js.ng/<br />● `|``|`fm/js/ad/<br />● `|``|`fm/openx<br />● `|``|`info/ad.js<br />● `|``|`info/adsv/<br />● `|``|`info/js.ng/<br />● `|``|`info/js/ad/<br />● `|``|`info/openx<br />● `|``|`org/ad.js<br />● `|``|`org/adsv/<br />● `|``|`org/js.ng/<br />● `|``|`org/js/ad/<br />● `|``|`org/openx<br />● `|``|`to/ad.js<br />● `|``|`to/adsv/<br />● `|``|`to/js.ng/<br />● `|``|`to/js/ad/<br />● `|``|`to/openx|
|2011-02-25            |登録しないと参照できないような罠系プロモーションのイメージをブロック（Block promotion images in the sidebar.）<br />● `|``|`nomura.co.jp/resource/image/sideparts/|
|2011-02-25            |迷惑な300x300バナーを非表示（Hide annoying 300x300 banners.）<br />● mail.ru`#``#`.banner|
|2011-02-25            |サードパーティのアフィリエイトをブロック（Block third-party affiliates.）<br />● `|``|`cashtrafic.com`^`$third-party|
|2011-02-25            |非表示フィルタを汎用化（Converted a site-specific element hiding filter to a generic one.）<br />● **nikkeibp.co.jp**`#``#`.header-banner -> `#``#`.header-banner|
|2011-02-25            |追跡クッキーをブロック（Block tracking cookie.）<br />● `|``|`nikkeibp.co.jp`^``*`/welcome$script|
|2011-02-24            |古い非表示フィルタを削除（Eliminated obsolete element hiding.）<br />● ~~nikkeibp.co.jp`#``#`.relatedPR~~<br />● ~~nikkeibp.co.jp`#``#`div[class`*`="`_`adsense"]~~<br />● ~~nikkeibp.co.jp`#``#``#`subcontent > div[style="width: 300px; height: 300px; margin-top: 10px;"]~~|
|2011-02-24            |広告ブロック後の空白部を非表示（Hide blocked AD blanks, reported by **@resubew** .）<br />● nikkeibp.co.jp`#``#`.header-banner|
|2011-02-24            |ビーコン生成スクリプトのブロックを含むトップページの調整（Top page adjustment for zai.diamond.jp .）<br />● `|``|`zai.diamond.jp/oo/<br />● zai.diamond.jp`#``#`.top-select|
|2011-02-24            |JavaScript の実行が止まってしまうのでコメントアウト（Commented out to avoid JavaScript stopping.）<br />● ~~/oo/$domain=zai.diamond.jp~~|
|2011-02-23            |正確さを向上させた（Adjusted for better accuracy.）<br />● zai.diamond.jp`#``#`a[href`*`="/oo/"] -> zai.diamond.jp`#``#`a[href`*`="/oo/**cc/tieup/**"]|
|2011-02-23            |サードパーティの広告最適化用トラッキングをブロック（Block third-party trackings for profiled ADs.）<br />● `|``|`dotomi.com`^`$third-party|
|2011-02-23            |mixi のサードパーティ広告をブロック（Block third-party ADs by mixi.）<br />● `|``|`mreco.jp`^`|
|2011-02-23            |サードパーティのポルノ系 iframe バナー広告をブロック（Block third-party porno iframe banner ADs.）<br />● `|``|`clicktrace.info`^`<br />● `|``|`exoclick.com`^`$third-party|
|2011-02-23            |サードパーティのポルノ系広告をブロック（Block third-party porno ADs.）<br />● `|``|`juicyads.com`^`$third-party|
|2011-02-23            |広告をブロック（Block ADs.）<br />● `|``|`biz/adsv/<br />● `|``|`com/adsv/<br />● `|``|`jp/adsv/<br />● `|``|`net/adsv/<br />● /textad.<br />● /right-ad-|
|2011-02-23            |サードパーティ広告スクリプトをブロック（Block ADs.）<br />● `|``|`liveuniversenetwork.com`^`|
|2011-02-23            |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`biz/ad.js<br />● `|``|`com/ad.js<br />● `|``|`jp/ad.js<br />● `|``|`net/ad.js<br />● `|``|`tv/ad.js|
|2011-02-23            |最適化に失敗していたフィルタを修正（Minor fix for optimization.）<br />● ~~/foresee/$script~~ -> /foresee/**`*`**$script<br />● ~~/image/banner/$third-party~~ -> /image/banner/**`*`**$third-party<br />● ~~/img/banner/$third-party~~ -> /img/banner/**`*`**$third-party<br />● ~~/wiselog/~~ -> /wiselog/**`*`**|
|2011-02-23            |重複して冗長的になっているパラノイド側フィルタを削除（Eliminated a duplicated redundant filter in the paranoid filter.）<br />● ~~`|``|`0pb.org`^`~~ -> ノーマル・フィルタに残る|
|2011-02-22            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`bbelements.com`^`$third-party|
|2011-02-22            |汎用フィルタ化した（Converted to generic filters.）<br />`|``|`fc2.com/js/ad/=><br />● `|``|`biz/js/ad/<br />● `|``|`com/js/ad/<br />● `|``|`jp/js/ad/<br />● `|``|`net/js/ad/<br />● `|``|`tv/js/ad/|
|2011-02-22            |サードパーティのアフィリエイトをブロック（Block third-party affiliates.）<br />● `|``|`zanox.com`^`$third-party|
|2011-02-22            |サードパーティの iframe バナー広告をブロック（Block third-party ADs like iframe banners.）<br />● `|``|`simply.com`^`$third-party|
|2011-02-22            |アクセス解析生成スクリプトをブロック（Block analytics generators.）<br />● `|``|`0pb.org`^`|
|2011-02-22            |パラノイド・フィルタで自動アフィリエイト・リンク化スクリプトをブロック（Block third-party affiliate generator with the **paranoid** filter, which automatically converts normal links into affiliated links with a simple third-party JavaScript. But visitors have nothing to do with affiliates, so that the scripts are blocked.）<br />● `|``|`viglink.com`^`$third-party|
|2011-02-22            |サードパーティの行動追跡スクリプトをブロック。彼らは広告ネットワークと似た「デバイス評判ネットワーク」でネットワーク上の行動データを集め、そのデバイスを使っている人が「良い人間」かどうかをチェックするらしい。できたとしても、かなり未来の話だ（Block third-party tracking scripts by iovation.com. They monitor users with their Device Reputation Network, which logs user behavior and tells, like God(?), whether the user is a good person or not. This is like a SF story, or I'm still sleeping ;-) ）<br />● `|``|`iesnare.com`^`<br />● /snare.js|
|2011-02-22            |アクセス解析をブロック（Block analytics.）<br />● /wanalytics/`*`<br />● /wanalytics-|
|2011-02-22            |HTTPS のアクセス解析をブロック（Block analytics for https.）<br />● `|`https://smetrics.|
|2011-02-22            |トラッキング用 1x1 画像生成スクリプトをブロック（Block tracking 1x1 image generators.）<br />● `|``|`allabout.co.jp/pts/js/|
|2011-02-22            |広告生成スクリプトをブロック（Block AD generators.）<br />● `|``|`allabout.co.jp/js/gm/|
|2011-02-22            |アクセス解析生成スクリプトをブロック（Block analytics generators.）<br />● `|``|`allabout.co.jp/js/mtx/|
|2011-02-22            |サードパーティのトラフィック売買スクリプトをブロック（Block third-party traffic trade scripts.）<br />● `|``|`trafficrevenue.net`^`$third-party|
|2011-02-22            |トラッキングをブロック（Block trackings.）<br />● /trackers/`*`$third-party|
|2011-02-22            |サードパーティの iframe バナーをブロック（Block third-party banner iframes.）<br />● `|``|`pasadserver.com`^`$third-party|
|2011-02-21            |迷惑なサードパーティのライブチャット・スクリプトをパラノイド・フィルタでブロック（Block annoying third-party live-chat scripts with the **paranoid** filter.）<br />● `|``|`liveperson.net`^`$third-party|
|2011-02-21            |汎用アクセス解析ブロッカーをファーストパーティに対応させた（Adjusted a generic analytics blockers for first-party scripts.）<br />● /analytics.$third-party -> /analytics.|
|2011-02-21            |サードパーティのスクリプトを生成するスクリプトをブロック（Block generator to call third-party scripts by webtrends.com .）<br />● /webtrendsasync.$script|
|2011-02-21            |サードパーティのスパイ・スクリプトをブロック（Block third-party spying scripts including analytics by gomez.com .）<br />● `|``|`axf8.net`^`|
|2011-02-20            |サードパーティの迷惑なライブチャット・スクリプトをパラノイド・フィルタでブロック（Block third-party annoying livechat scripts with paranoid filter.）<br />● `|``|`livechatinc.net`^`|
|2011-02-20            |ポルノ系アフィリエイトリンクを非表示（Hide porn affiliate links.）<br />● `#``#`a[href`*`="media-b.jp/hbcount/"]<br />● `#``#`a[href`*`="/?vpab0"]<br />● `#``#`a[href`*`="/?vpca0"]<br />● `#``#`a[href`*`="/?vpch0"]<br />● `#``#`a[href`*`="/?vpcy0"]<br />● `#``#`a[href`*`="/?vpcz0"]<br />● `#``#`a[href`*`="/?vpee0"]|
|2011-02-20            |ドミノ・ピザで発生していたファースト・パーティス・クリプトの誤作動を避けるため、オプションを調整（Adjusted option to avoid false positives on first-party web sites found at dominos.com pizza delivery tracking service.）<br />● /tracker/`*` -> /tracker/`*`**$third-party**|
|2011-02-20            |Real Media の別名ドメインを使った 1x1 画像生成スクリプトをブロック（Block 1x1 image generator for tracking by Real Media.）<br />● `|``|`mookie1.com`^`|
|2011-02-20            |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`ad4game.com`^`$third-party|
|2011-02-20            |geoip を使った位置特定スクリプトをパラノイド・フィルタでブロック（Block annoying geoip scripts with paranoid filter.）<br />● /geoip.js$third-party<br />● `|``|`maxmind.com`^`$third-party|
|2011-02-20            |geoip を使った位置特定スクリプトをブロック（Block geoip scripts.）<br />● `|``|`maxmind.com`^`$third-party|
|2011-02-20            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`conism.com`^`$third-party|
|2011-02-20            |サードパーティのポルノ系広告をブロック（Block third-party porn ADs.）<br />● `|``|`whaleads.com`^`<br />● `|``|`livejasmin.com`^`$third-party|
|2011-02-20            |ＰＲ iframe 広告をブロック（Block PR AD iframes. Thanx **medalgame** for reporting.）<br />● `|``|`pr.wikiwiki.jp`^`|
|2011-02-19            |悪意のある iframe や スクリプト満載のドメインをブロック（Block all at hoerbuch.in, which call malicious iframe and scirpts.）<br />● `|``|`hoerbuch.in`^`|
|2011-02-19            |サードパーティの合法ドラッグサイトへのリダイレクション・ドメインをブロック（Block third-party redirection leading to legitimage drugs.）<br />● `|``|`tracking.to`^`|
|2011-02-19            |スパムでよく見かけるバイアグラ系の薬局サイトへ誘導する iframe をブロック（Block third-party iframes leading to spam landing page like viagra pharmacy.）<br />● `|``|`pillendienst.com`^`$third-party|
|2011-02-19            |フィッシングサイトへ誘導するサードパーティの iframe をブロック（Block third-party iframes leading to phishing.）<br />● `|``|`software-archiv.com`^`$third-party|
|2011-02-19            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`friendlyduck.com`^`$third-party|
|2011-02-19            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`ourstats.de`^`$third-party|
|2011-02-19            |サードパーティのポルノ系広告をブロック（Block third-party porn ADs.）<br />● `|``|`mydirtyhobby.com`^`$third-party|
|2011-02-19            |mouseflow.com , webcams.com のサードパーティ・スクリプトを配布する身代わりドメインをブロック（Block third-party substitutive domains used to distribute scripts from mouseflow.com , webcams.com...）<br />● `|``|`elekted.com`^`|
|2011-02-19            |サードパーティのマウス操作追跡スクリプトをブロック（Block third-party mouse-tracking scripts.）<br />● `|``|`mouseflow.com`^`$third-party|
|2011-02-19            |サードパーティのアクセス解析をブロック（Block third-party analytics.）<br />● `|``|`tofour.net`^`$third-party|
|2011-02-19            |プロモーション画像をブロックし、要素を非表示（Block and hide promotin, reported by **@resubew** .）<br />● `|``|`yimg.jp/images/`*`/pr/<br />● yahoo.co.jp`#``#``#`promoareaM|
|2011-02-19            |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`adserver.yahoo.co.jp`^`<br />● `|``|`adserver.yahoo.com`^`|
|2011-02-19            |1x1 画像ビーコンをブロック（Block a 1x1 image beacon, reported by **@resubew** .）<br />● `|``|`b10.yahoo.co.jp`^`|
|2011-02-19            |アクセス解析付きリンクを非表示（Hide AD links with analytics.）<br />● `#``#`a[href`*`="utm\_medium=ad"]|
|2011-02-18            |静的な Google カスタム検索の広告を非表示（Hide google custom search ADs）<br />● www.google.com,www.google.co.jp`#``#`.ra|
|2011-02-18            |非表示フィルタの~~精度を向上させた~~例外を追加（Adjusted element hiding filter for better mutching.）<br />● `#``#`a[href`*`="//ard.yahoo.co.jp"] -> **~chiebukuro.yahoo.co.jp**`#``#`a[href`*`="//ard.yahoo.co.jp]|
|2011-02-18            |ＰＲリンクを非表示にするフィルタを（記事内のリンクが消えるので）パラノイド・フィルタに追加（Hide PR links. Added to the paranoid filter, which hides links in the article. Thanx **@resubew** for reporting.）<br />● mycom.co.jp`#``#`a[href`*`="mycom.co.jp/cgi-bin/pr/"]|
|2011-02-17            |広告スクリプトを含む HTML をブロック（Block AD scripts included in html.）<br />● .ca.html|
|2011-02-17            |journal.mycom.co.jp 等で使われる広告とアクセス解析のスクリプトをブロック（Block AD and analytics scripts used around journal.mycom.co.jp .）<br />● -ads.ca.$script<br />● -utm.ca.$script|
|2011-02-17            |アクセス解析スクリプトをブロック（Block analytics.）<br />● `|``|`urchin.com`^`$third-party|
|2011-02-17            |ヘッダー広告を非表示（Hide header ADs.）<br />● `#``#`.headerAd|
|2011-02-17            |アクセス解析をブロック（Block analytics.）<br />● `|``|`r.popin.cc`^`|
|2011-02-17            |広告とアクセス解析のスクリプトをブロック（Block AD and analytics scripts.）<br />● `|``|`lolipop.jp/ralite/|
|2011-02-17            |サードパーティのツールバー・スクリプトをパラノイド・フィルタでブロック（Block annoying toolbar in the paranoid filter.）<br />● `|``|`wibiya.com`^`$third-party|
|2011-02-17            |サードパーティの広告スクリプトをブロック。中にはサーチ結果のキーワードを再利用した機能ややユーザーに有用なプレビューや選択部分のマルチ検索機能もありそうなのでパラノイドに追加した（Block third-party AD scripts in the paranoid filter, which also include GRAY function like search keyword tapping and WHITE function like preview and multi-search.）<br />● `|``|`popin.cc`^`$third-party|
|2011-02-17            |アクセス解析をブロック（Block analytics.）<br />● `|``|`access.journal.mycom.co.jp`^`|
|2011-02-17            |オプションを微調整（Minor option adjustment.）<br />● `|``|`linksynergy.com`^`**$third-party** -> `|``|`linksynergy.com`^`|
|2011-02-16            |サードパーティのトラッキング用 1x1 画像をブロック（Block third-party 1x1 image trackers.）<br />● `|``|`nastydollars.com`^`$third-party|
|2011-02-16            |アクセス解析とトラッキング用 1x1 画像を生成するサードパーティ・スクリプトをブロック（Block analytics and 1x1 image tracker. Thanx **@resubew** for reporting!）<br />● `|``|`sbiall.com`^`|
|2011-02-16            |有料でツイッターのフォロワー獲得を目的とするサードパーティ広告をブロック（Block twitter-like iframe ADs.）<br />● `|``|`featuredusers.com`^`$third-party|
|2011-02-16            |リファラー解析で検索エンジンの検索語を盗聴するサードパーティ・スクリプトをブロック（Block referer-stealing scripts.）<br />● `|``|`seoparts.net`^`$third-party|
|2011-02-16            |汎用選択肢が body にマッチして全体が非表示にされるのを否定擬似クラスを使って避けた（Added negation pseudo-class to universal selecters to avoid hiding the whole body element. This false positive is reported by **bland** via Issue 18 (on Google Code), Thanx!!）|
|2011-02-15            |パラノイド・フィルタのドメイン例外を追加（Added domain exception in the paranoid filter. Thanx **@tanahata** for reporting!）<br />● `|``|`google-analytics.com`^`$domain=**~grammy.com`|`**~web-cache.chocomaru.com|
|2011-02-15            |サードパーティのポップアップ／アンダー広告スクリプトとその支払いページへのリダイレクションをブロック（Block third-party popup/under porn AD scripts and redirection pages leading to landing purchasing pages.）<br />● `|``|`xcams.com`^`$third-party<br />● `|``|`plugin-x.com`^`$third-party<br />● `|``|`esecure-transaction.com`^`|
|2011-02-15            |トラッキング用スクリプトをブロック（Block tracking scripts.）<br />● `|``|`ismedia.jp/oo/|
|2011-02-15            |迷惑なポップアップ広告スクリプトをブロック（Block annoying popup AD scripts.）<br />● `|``|`adcolo.com`^`$third-party<br />● `|``|`sponsorads.de`^`|
|2011-02-15            |サードパーティの広告スクリプトをブロック（Block third-party AD scripts.）<br />● `|``|`adfox.ru`^`$third-party<br />● `|``|`adwolf.ru`^`$third-party|
|2011-02-15            |広告・アクセス解析スクリプトをブロック（Block AD and analytics scripts by axyz.co.jp.）<br />● /axyzsdk.$script|
|2011-02-14            |イメージ検索のトップに表示される静的な広告テーブルを非表示（Hide Ads displaed at the top of the result on image searches.）<br />● www.google.com,www.google.co.jp`#``#`.ts[style`*`="height:"][style`*`="92px"]|
|2011-02-14            |ファッション系サイトに偽装した glam.com で有名な広告会社 Glam Media の別名ドメインをブロック：[参考までにTechCrunch の記事](http://jp.techcrunch.com/archives/is-glam-a-sham/)（Block Aliases of Glam Media, notorious as fashon-disguised AD company using glam.com .）<br />● `|``|`glammedia.com`^`$third-party<br />● `|``|`glam.jp`^`$third-party<br />● `|``|`glam.co.jp`^`$third-party|
|2011-02-14            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`biglobe.ne.jp/img/bn/|
|2011-02-14            |Google 広告設定用ファイルをブロック（Block first-party Google AD supplemental scripts.）<br />● /google300.$script<br />● /google728.$script|
|2011-02-14            |静的な広告リダイレクションを非表示（Hide static AD redirections.）<br />● biglobe.ne.jp`#``#`a[href`*`="go.biglobe.ne.jp/c/"]|
|2011-02-14            |静的な広告ブロックを非表示（Hide static AD blocks.）<br />● news.biglobe.ne.jp`#``#`.praTB|
|2011-02-14            |サードパーティの 1x1 画像を生成する bluemetrix.com のアクセス解析スクリプトをブロック（Block third-party 1x1 image generating analytics by bluemetrix.com .）<br />● `|``|`japanmetrix.jp`^`<br />● `|``|`bmmetrix.com`^`<br />● `|``|`statistik-gallup.net`^`<br />● /bmv10.js<br />● /bmv11.js<br />● /bmv12.js<br />● /bmv13.js|
|2011-02-13            |ＰＲボックス広告を非表示（Hide PR box）<br />● q.hatena.ne.jp`#``#`.job|
|2011-02-12            |トラッキングと広告フレームをブロック（BLock tracking and AD frames.）<br />● `|``|`megaupload.com/mc.php?|
|2011-02-12            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`avazu.net`^`|
|2011-02-12            |サードパーティのアクセス解析と広告をブロック（Block third-party analytics and ADs.）<br />● `|``|`avazudsp.net`^`$third-party|
|2011-02-12            |アクセス解析パラメータ付き iframe を生成するスクリプトをブロック（Block AD iframe generator with analytics info as parameter.）<br />● `|``|`megaclick.com`^`$third-party|
|2011-02-12            |efrontier.com のサードパーティ 1x1 画像生成スクリプトをブロック（Block third-party 1x1 image generators by efrontier.com .）<br />● `|``|`everestjs.net`^`|
|2011-02-12            |"Site Speed Laboratory" での誤作動を避けるホワイトリストを追加（Added to avoid false positives in "Site Speed Laboratory".）<br />● @@`|``|`indeep76.com`^`$elemhide|
|2011-02-12            |サードパーティの広告バナーをブロック（Block third-party AD banners.）<br />● `|``|`20serve.com`^`|
|2011-02-12            |clicksor.com で有名な "Yesup Ecommerce Solutions" のサードパーティ広告スクリプト、1x1 画像トラッキングやリダイレクトをブロック（Block "Yesup Ecommerce Solutions" group domains like clicksor.com, which are the cause of third-party ADs like popup/under, 1x1 image trackings and redirections.）<br />● `|``|`hatid.com`^`<br />● `|``|`lzjl.com`^`<br />● `|``|`myroitracking.com`^`<br />● `|``|`visitorpath.com`^`$third-party|
|2011-02-12            |閉じるタイミングで表示される迷惑なポップアップ広告をブロック（Block annoying popup scirpts when you exit the page.）<br />● /exitPopup.$script|
|2011-02-12            |サードパーティのポルノ系広告をブロック（Block third-party porn ADs.）<br />● `|``|`imlive.com`^`$third-party|
|2011-02-12            |サードパーティのアフィリエイト広告をブロック（Block third-party porn affiliates.）<br />● `|``|`pussycash.com`^`$third-party|
|2011-02-12            |サードパーティのポルノ系広告をブロック（Block third-party porn ADs）<br />● `|``|`adultfriendfinder.com`^`$third-party|
|2011-02-12            |迷惑なポルノ系ポップアップ広告のランディングページをブロック（Block annoying porn popup AD landing pages）<br />● `|``|`creatives.livejasmin.com`^`|
|2011-02-12            |ポルノ系広告生成スクリプトをブロック（Block porn AD generators and iframes.）<br />● `|``|`banner1.pornhost.com`^`|
|2011-02-12            |0x0 iframe を含むサードパーティ・ポルノ系広告をブロック（Block third-party porn 0x0 iframe ADs.）<br />● `|``|`adsurve.com`^`|
|2011-02-12            |iframe を含むサードパーティ・ポルノ系広告をブロック（Block third-party porn ADs including iframes.）<br />● `|``|`ero-advertising.com`^`$third-party|
|2011-02-11            |CyberAgent の microad.jp を含むサードパーティ広告ジェネレーターをブロック（Block CyberAgent AD generators which include microad.jp scripts.）<br />● `|``|`ad-recommend.com`^`|
|2011-02-11            |activecore.jp のサードパーティ・トラッキング・クッキーや 1x1 画像をブロック（Block tracking cookie and 1x1 image generator by activecore.jp.）<br />● `|``|`a-cast.jp`^`|
|2011-02-11            |サードパーティ提供で迷惑なライブ・チャットのポップアップをパラノイド・フィルタでブロック（Block annoying pop up for live chat with the Paranoid filter）<br />● `|``|`53kf.com`^`$third-party|
|2011-02-11            |Google 系で使われる「HTTP 204 No Content」を返すリクエストをブロック（Block, probably, analytics requests used at google web sites which return HTTP 204 No Content .）<br />● /csi?v=|
|2011-02-11            |Google リアルタイム検索でご作動していたフィルタを修正（Fixed element hiding id selector to avoid false positive in the real-time search pages, reported by **@resubew** .）<br />● ~~www.google.com,www.google.co.jp`#``#``#`**rhs\_block**~~ -> www.google.com,www.google.co.jp`#``#``#`**mbEnd**|
|2011-02-10            |サードパーティのゲーム広告をブロック（Block third-party game ADs.）<br />● `|``|`game-advertising-online.com`^`$third-party|
|2011-02-10            |フラッシュ広告生成スクリプトをブロック（Block flash AD generators.）<br />● `|``|`adv.letitbit.net`^`|
|2011-02-10            |1x1 画像や iframe を生成するアクセス解析スクリプトをブロック（Block analytics script, which generates 1x1 images and iframes）<br />● `|``|`c.microsoft.com`^`|
|2011-02-10            |MediaShakers のサードパーティ iframe 広告をブロック（Block MediaShakers third-party iframe ADs.）<br />● `|``|`media-servers.net`^`|
|2011-02-10            |WebTrends のアクセス解析スクリプトをブロック（Block WebTrends analytics scripts.）<br />● /sdc.js<br />● /sdc1.js<br />● /sdctag.$script<br />● /sdctag1.$script|
|2011-02-09            |フィルタを修正（Switched to better one. Many thanks to **@tanahata** ）<br />● ~~mail.google.com`#``#`.oM~~ -> &view=ad&<br />|
|2011-02-09            |アクセス解析をブロック（Block third-party analytics.）<br />● `|``|`aqtracker.com`^`|
|2011-02-09            |brainpad.co.jp の広告最適化スクリプトをブロック（Block third-party AD optimizing helper scripts produced by brainpad.co.jp.）<br />● `|``|`adtracker.jp`^`|
|2011-02-09            |追跡スクリプトをブロック（Block tracking scripts.）<br />● /tracker/`*`|
|2011-02-09            |brainpad.co.jp のサードパーティ提供自動オススメ商品紹介スクリプトをブロック（Block third-party automated product recommendation scripts produced by brainpad.co.jp.）<br />● `|``|`rtoaster.jp`^`$third-party|
|2011-02-08            |静的なスポンサードリンクを非表示（Hide static sponsored links.）<br />● `#``#`a[href`*`=".googlesyndication.com/aclk?sa="]|
|2011-02-08            |スポンサードリンクを含むボックスを非表示（Hide sponsored link boxes）<br />● japan.cnet.com`#``#`.tieup|
|2011-02-08            |静的なスポンサードリンクを非表示（Hide static sponsored links）<br />● japan.cnet.com`#``#`a[href`*`="//japan.cnet.com/click/"]<br />● japan.cnet.com`#``#`a[href`*`="//japan.zdnet.com/click/"]|
|2011-02-08            |静的なＰＲリンクを非表示（Hide static PR links）<br />● japan.cnet.com`#``#`a[href`*`="//japan.cnet.com/extra/"]|
|2011-02-08            |静的なＰＲ広告ボックスを非表示（Hide static PR AD boxes）<br />● japan.cnet.com`#``#`.menu\_recruit|
|2011-02-08            |右カラムに表示される静的なテキスト広告をブロック（Block static text ADs to the right.）<br />● ~~mail.google.com`#``#`div[id=":kc"]~~ -> ~~mail.google.com`#``#`div[id=":ku"]~~ -> mail.google.com`#``#`.oM|
|2011-02-08            |重複フィルタを削除（Eliminated dublicated filters.）<br />● ~~`|``|`clients1.google.co`*`/generate`_`204~~ -> /generate`_`204<br />● ~~`|``|`youtube.com/generate`_`204~~ -> /generate`_`204|
|2011-02-08            |汎用化した（Generalized.）<br />● `|``|`youtube.com/js/`*``_`watch`_``*``_`ad. -> `_`request`_`ad.<br />● `|``|`google.co`*`/uds/api/ads/ -> /api/ads/`*`|
|2011-02-08            |トラッキング目的のパラメータ付きサブリクエストをブロック（Block tracking sub-requests.）<br />● `|``|`youtube.com/s?|
|2011-02-08            |サムネイルやアイコンが消えたりするため、下記フィルタをコメントアウト（Commented out a cause of false positive reported by **@resubew**.）<br />● ~~`|``|`ytimg.com/yt/img/pixel-~~|
|2011-02-07            |アクセス解析と思われる 1x1 画像をブロック（Block 1x1 images for analytics.）<br />● `|``|`goo.ne.jp/log/|
|2011-02-07            |検索結果に表示される静的なスポンサード・リンクを非表示（Block static sponsored links displayed in the SERPs.）<br />● `#``#`a[href`*`=".google.co.jp/aclk?sa="]<br />● `#``#`a[href`*`=".google.com/aclk?sa="]<br />● `#``#`a[href`*`="//rd.xlisting.jp"]|
|2011-02-07            |スポンサーのミスタイプに対応（Hide sponsor typo blocks.）<br />● goo.ne.jp`#``#`.sponser|
|2011-02-07            |プロモーション広告ボックスを非表示（Hide promotion box.）<br />● youtube.com`#``#`.ads-pyv|
|2011-02-07            |トラッキング目的らしき 1x1 画像をブロック（Block 1x1 images.）<br />● `|``|`ytimg.com/yt/img/pixel-|
|2011-02-07            |誤作動を起こしているフィルタを削除（Eliminated false positive reported by **@tanahata** .）<br />● ~~`|``|`ytimg.com/yt/swfbin/watch`_`~~<br />● ~~`|``|`ytimg.com/yt/swfbin/watch-~~|
|2011-02-07            |gendai.net の広告バナー広告をブロックし誤検出を修正した（Eliminated ADs and false positives in the gendai.net .）<br />● `|``|`gendai.net/img/banner/<br />● gendai.net`#``#``*`[id`^`="adingo`_`"]<br />● ~nicovideo.jp`#``#`a[href`*`="/ads/"] -> **~gendai.net,**~nicovideo.jp`#``#`a[href`*`="/ads/"]|
|2011-02-07            |ad.yieldmanager.com のほぼエイリアスとして使われているドメインをブロック（Block ADs used as alias of ad.yieldmanager.com .）<br />● `|``|`adnetwork.net`^`$third-party|
|2011-02-07            |サードパーティの 1x1 画像とアダルト広告スクリプトをブロック（Block 1x1 tracking images and AD scripts.）<br />● `|``|`fpcclicks.com`^`|
|2011-02-07            |youtube.com で使われている広告関連及びアクセス解析のオブジェクトをブロック（Block youtube AD and analytics objects.）<br />● `|``|`youtube.com/js/`*``_`watch`_``*``_`ad.<br />● `|``|`ytimg.com/yt/swfbin/ad-<br />● `|``|`ytimg.com/yt/swfbin/ad3-<br />● `|``|`ytimg.com/yt/swfbin/watch-<br />● `|``|`ytimg.com/yt/swfbin/watch`_`|
|2011-02-06            |広告スクリプトを更に生成するスクリプトをブロック（Block AD script generators.）<br />● `|``|`google.co`*`/uds/api/ads/|
|2011-02-06            |HTTP ステータス「204 No Content」を返すだけのリクエストをブロック（Block redundant requests which result in responding http 204.）<br />● /gen\_204|
|2011-02-06            |バナー広告をブロック（Block banner ADs.）<br />● `|``|`guzeloyunlar.web.tr`^`$third-party|
|2011-02-06            |迷惑なポップアップ・スクリプトをブロック（Block annoying popup scripts.）<br />● `|``|`reali.st`^`$third-party|
|2011-02-06            |アクセス解析をブロック（Block analytics.）<br />● `|``|`onlinewebstat.com`^`$third-party|
|2011-02-06            |ペニーオークションの広告リンクをブロック（Hide penny auction AD links investigated by **@resubew**.）<br />● `#``#`a[href`*`="auc-life.org/?"]<br />● `#``#`a[href`*`="okone.jp/?"]|
|2011-02-06            |コンテンツにオーバーレイ表示して見えなくするスクリプトをブロック（Block an annoying veil script over the contents.）<br />● `|``|`picleet.com/modalfiles/modal.$script|
|2011-02-06            |サードパーティのアダルト広告をブロック（Block third-party porn ADs）<br />● `|``|`videosz.com`^`$third-party|
|2011-02-06            |サードパーティの広告をブロック（Block third-party ADs.）<br />● `|``|`contentabc.com`^`|
|2011-02-06            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`tbn.ru`^`$third-party<br />● `|``|`imageporter.com`^`$third-party|
|2011-02-06            |評判の悪い（[McAfee SiteAdvisor](http://www.siteadvisor.com/sites/bannerbank.ru/msgpage)、[WOT](http://www.mywot.com/en/scorecard/bannerbank.ru)、[Google Safe Browsing](http://google.com/safebrowsing/diagnostic?site=bannerbank.ru)）サードパーティの広告をブロック（Block notorious third-party iframe ADs.）<br />●  `|``|`bannerbank.ru`^`$third-party|
|2011-02-06            |サードパーティの 1x1 画像をブロック（Block third-party 1x1 images.）<br />● `|``|`counter.rambler.ru`^`|
|2011-02-06            |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`admulti.com`^`$third-party|
|2011-02-06            |古過ぎる非表示要素フィルタを削除（Eliminated probably too old element hiding filter. Thanx for reporting **taotao**.）<br />● ~~atpages.jp`#``#`body > div:first-of-type~~|
|2011-02-05            |レイアウト崩壊を避けるため非表示要素フィルタの例外を追加（Adde an exception to avoid layout collapse reported by **@resubew**.）<br />● `#``#``*`[id`*`="-ad-"] -> ~foreignaffairs.com`#``#``*`[id`*`="-ad-"]|
|2011-02-05            |非表示要素フィルタの誤作動を例外追加で回避。ＰＲ系は誤作動発生次第コメントアウトする以前からの方針を踏襲（Added exception to the false positives reported by **@resubew**.）<br />● `#``#`a[href`*`="/pr-"] -> **! ~ipss.go.jp**`#``#`a[href`*`="/pr-"]<br />● `#``#`a[href`*`="-ad/"] -> **~ipss.go.jp**`#``#`a[href`*`="-ad/"]<br />● `#``#``*`[class`*`="-ad-"] -> **~foreignaffairs.com**`#``#``*`[class`*`="-ad-"]|
|2011-02-05            |アクセス解析をブロック（Block analytics.）<br />● /wiselog/|
|2011-02-04            |オプションを調整（Adjusted blocking option.）<br />● `|``|`**bannercode.**dtiserv2.com`^` -> `|``|`dtiserv2.com`^`|
|2011-02-04            |サードパーティのアダルト広告をブロック（Block third-party porn ADs.）<br />● `|``|`sakuralive.com`^`$third-party<br />● `|``|`adultadworld.com`^`$third-party|
|2011-02-04            |サードパーティの広告とアクセス解析スクリプトをブロック（Block AD and analytics, which includes openstat.net .）<br />● `|``|`kavanga.ru`^`$third-party|
|2011-02-04            |サードパーティのアクセス解析スクリプトをブロック（Block third-party analytics.）<br />● `|``|`openstat.net`^`$third-party|
|2011-02-03            |カウンタースクリプトをブロック（Block counter scripts）<br />● /counter/$~image|
|2011-02-03            |アクセス解析をブロック（Block analytics.）<br />● `|``|`mc.yandex.ru`^`|
|2011-02-03            |サードパーティのバナー広告をブロック（Block third-party banner ADs.）<br />● `|``|`kiev.ua`^`$third-party|
|2011-02-03            |サードパーティの商品広告スクリプトをブロック（Block third-party merchandise advertising scripts.）<br />● `|``|`hit-sales.ru`^`$third-party|
|2011-02-03            |サードパーティのスクリプトでフィッシングサイトのポップアップ広告をブロック（Block third-party annoying pop-up scripts, promoting phishing websites.）<br />●  `|``|`usagc.org`^`$third-party|
|2011-02-03            |悪名高い am10.ru や usagc.org のスクリプトを呼び出すサードパーティ・ポップアンダー広告スクリプトをブロック（Block third-party pop-under AD scripts used with notorious am10.ru and usagc.org .）<br />● `|``|`advmaker.ru`^`$third-party|
|2011-02-03            |アクセス解析と思われるサードパーティ・スクリプトをブロック。参考：[Google セーフブラウジング](http://google.com/safebrowsing/diagnostic?site=lifestats.ru) にて「不正なソフトウェアをホストしていたかどうか」に「5 個のドメインを感染」とある（Block annoying third-party cookie accessing scripts probably used for analytics.）<br />● `|``|`lifestats.ru`^`|
|2011-02-03            |robtex.com の非表示フィルタを更新（Updated an element hiding rule.）<br />● ~~robtex.com`#``#`.dst > div[style`*`="width: 728px;"][style`*`="height: 90px;"]~~ , ~~robtex.com`#``#`.div0 > div[style`*`="height: 285px;"][style`*`="width: 804px;"]~~ -> robtex.com`#``#``*`[id`^`="xad"]|
|2011-02-02            |サードパーティの類似製品リスティングスクリプトをブロック（block third-party similar product listing scripts.）<br />● `|``|`superfish.com`^`$third-party|
|2011-02-02            |トラッキング目的らしきパラメータ付き 1x1 画像をブロック（Block probably tracking 1x1 image with parameters.）<br />● /`_``_`onedot?c=|
|2011-02-02            |誤作動を避けるための例外を追加（Added exception to avoid false positives.）<br />● `#``#``*`[class`*`="adsense"] -> **~wikia.com**`#``#``*`[class`*`="adsense"]|
|2011-02-02            |トラッキング 1x1 画像をブロック（Block 1x1 tracking images.）<br />● `|``|`spylog.com`^`|
|2011-02-02            |トラッキング 1x1 画像を生成するスクリプトをブロック（Block 1x1 image generating scripts including openstat.net and tns-counter.ru .）<br />● `|``|`adriver.ru`^`$third-party|
|2011-02-02            |0x0画像トラッキング程度は当たり前で [インジェクション](http://jvnrss.ise.chuo-u.ac.jp/csn/index.cgi?p=winzipices.cn+www.bluell.cn+www.ririwow.cn) や [ウィルスのダウンロード元](http://www.mcafee.com/japan/security/virG2008.asp?v=Generic%20Downloader.cr) になっていて、[McAfee SiteAdvisor](http://www.siteadvisor.com/sites/51.la/msgpage)、[WOT](http://www.mywot.com/en/scorecard/51.la)、[Google Safe Browsing](http://google.com/safebrowsing/diagnostic?site=51.la) で評判の悪いドメインをブロック（Block malicious domain used with virus, injection and have too bad reputation.）<br />● `|``|`51.la`^`$third-party|
|2011-02-01            |コンテンツに関係なく表示されるショッピング・リンクを非表示（Hide static shopping links irrelevant to contents.）<br />● `#``#`a[href`*`=".bingshopping.jp/price/isearch/"]|
|2011-02-01            |サードパーティのアナリティクスをブロック（Block third-party analytics.）<br />● `|``|`feedjit.com`^`$third-party|
|2011-02-01            |評判が悪過ぎる（例１：[YouTubeのCPAleadスパム](http://blog.f-secure.jp/archives/50440151.html)、例２：[ついったー 本日の@replyボム（スパム）の記録](http://d.hatena.ne.jp/nofrills/20090811/p1)） cpalead.com を全面的にブロック（Block [notorious](http://blog.f-secure.jp/archives/50440151.html) cpalead.com and hide links, which offers "incentive based surveys" annoying way. You can find too bad reputations at [McAfee SiteAdvisor](http://www.siteadvisor.com/sites/cpalead.com/msgpage) , [WOT](http://www.mywot.com/en/scorecard/cpalead.com) and [CPAlead Spam on YouTube - F-Secure Weblog](http://www.f-secure.com/weblog/archives/00002019.html) .）<br />● `|``|`cpalead.com`^`$third-party<br />● `#``#`a[href`*`=".cpalead.com"]|
|2011-02-01            |Issue Report で非表示フィルタが誤作動する問題に再度対応。$elemhide を使っているので Adblock Plus 対応バージョンを 1.2 に変更（Added "reports.adblockplus.org" as White list with Element Hiding option, Which changes minimum requirements of Adblock version to 1.2 . Thanx for reporting **@resubew** ）<br />● @@`|``|`reports.adblockplus.org`^`$elemhide|
|2011-02-01            |サードパーティの広告スクリプトをブロック（Block third-party AD scripts.）<br />● `|``|`redtram.com`^`$third-party|
|2011-02-01            |無駄にでかく(264 KB!!)て [SiteAdvisor](http://www.siteadvisor.com/sites/ucoz.net/msgpage) + [Google Safe Browsing](http://google.com/safebrowsing/diagnostic?site=ucoz.net) + [WOT](http://www.mywot.com/en/scorecard/ucoz.net) で不評のサードパーティ・スクリプトをブロック（Block too big(264 KB!!) and notorious(SiteAdvisor + Google Safe Browsing + WOT) third-party scripts）<br />● `|``|`ucoz.net`^`$third-party|
|2011-02-01            |[am10.ru](http://www.mywot.com/en/scorecard/am10.ru)(alias of advmaker.ru) のサードパーティ広告スクリプトをブロック（Block an alias domain of advmaker.ru, which distribute third-party scripts.）<br />● `|``|`am10.ru`^`$third-party|
|2011-02-01            |サードパーティのプロファイリング用スクリプトをブロック（Block third-party profiling scripts by AdaptiveBlue.）<br />● `|``|`smrtlnks.com`^`$third-party<br />● `|``|`adaptiveblue.com`^`|
|2011-02-01            |サードパーティ自動アフィリエイト・リンク化スクリプトを提供する skimlinks.com(Skimbit) の別名ドメインをブロック（Block an alias of skimlinks.com(Skimbit), which offer third-party scripts making user contents into affiliate links automatically.）<br />● `|``|`skimresources.com`^`$third-party|
|2011-02-01            |~~ドメイン指定のない非表示要素フィルタに reports.adblockplus.org 例外を追加~~|
|2011-01-31 Mon        |広告 iframe をブロック（Block AD iframe.）<br />● `|``|`swi-adserver.com`^`$third-party|
|2011-01-31 Mon        |不可視 iframe をブロック（Block invisible iframe redirected to magnetic.is）<br />● `|``|`domdex.com`^`|
|2011-01-31 Mon        |サードパーティの広告スクリプトをブロック（Block third-party AD scripts.）<br />● `|``|`247realmedia.com`^`$third-party<br />● `|``|`chango.com`^`$third-party<br />● `|``|`adbull.com`^`$third-party<br />● `|``|`cpxadroit.com`^`$third-party<br />● `|``|`webgiantmedia.com`^`$third-party<br />● /adnetworks.$script（reported by **@resubew** ）<br />● `|``|`adnetworks.co.jp`^`$third-party（reported by **@resubew** ）|
|2011-01-31 Mon        |iframe 広告をブロック（Block iframe ADs.）<br />● `|``|`buddytv.com/ads/|
|2011-01-30 Sun        |トラッキングで使われる 1x1 画像をブロック（Block 1x1 images used for tracking with **Paranoid** filter.）<br />● /1x1.gif<br />● /1x1.jpg<br />● /1x1.jpeg<br />● /1x1.png|
|2011-01-30 Sun        |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`z5x.net/$third-party|
|2011-01-30 Sun        |バナーをブロックしたあとに出来る無様な空白を非表示<br />● lavasoft.jp`#``#``#`firstpagebanner|
|2011-01-30 Sun        |広告で頻繁に使われるパスをブロック（Block AD objects.）<br />● /adserve/`*`<br />● /customads/`*`<br />● `_`customads`_`|
|2011-01-30 Sun        |誤作動フィルタをコメントアウト（Commented out a filter that cause false positive, reported by **A&G** via blog.）<br />● /newzia/`*` -> **!** /newzia/`*`|
|2011-01-30 Sun        |アクセス解析サービス終了通知に紛れ込ませた広告をブロック（Block "End of Service" notices with ADs, reported by **@tanahata**.）<br />● `|``|`analyzer`*`.fc2.com/analyzercook.|
|2011-01-30 Sun        |1x1アクセス解析用画像をブロック（Block a 1x1 image for analytics.）<br />● `|``|`media.fc2.com`^`|
|2011-01-29 Sat        |アフィリエイトらしいリンクを非表示（Hide affiliate? links, originally reported by **@tanahata**.）<br />● `#``#`a[href`*`=".super-search.jp/"]|
|2011-01-29 Sat        |広告表示と再検索スクリプト読み込みを含むヘッダー表示スクリプトをブロック（Block a script including AD and RE-search function reported by **@tanahata**.）<br />● `|``|`blog.livedoor.jp/`*`/settings/header.$script|
|2011-01-29 Sat        |fc2アクセス解析の更新に対応（Updated path used for analytics. Thanx for reporting: **@tanahata** ）<br />● `|``|`analyzer`*`.fc2.com**`^``*`**/ana/ -> `|``|`analyzer`*`.fc2.com/ana/|
|2011-01-29 Sat        |サードパーティのアフィリエイトをブロック（Block third-party affiliates.）<br />● `|``|`zanox-affiliate.de`^`$third-party|
|2011-01-29 Sat        |[Adlabs Media Network](http://medianet.adlabs.ru/) のエイリアス・ドメインをブロック（Block an alias domain of Adlabs Media Network.）<br />● `|``|`luxup.ru`^`|
|2011-01-29 Sat        |アダルト広告スクリプトをブロック（Block porno AD scripts.）<br />● `|``|`livejasmin.com/iframes/`_``_``_`ljlad/|
|2011-01-28 Fri        |サードパーティのアダルト広告をブロック<br />● `|``|`videosz.com`^`$third-party<br />● `|``|`camads.net`^`$third-party<br />● `|``|`pornhublive.com`^`$third-party|
|2011-01-28 Fri        |評判の悪すぎる FriendFinder Networks（[pop6.com](http://www.mywot.com/en/scorecard/pop6.com)、[medleyads.com](http://www.mywot.com/en/scorecard/medleyads.com)、[xmatch.com](http://www.mywot.com/en/scorecard/xmatch.com)）をブロック（Block FriendFinder Networks websites, which have too bad reputation at WOT and SiteAdvisor.）<br />● `|``|`pop6.com`^`$third-party<br />● `|``|`medleyads.com`^`<br />● `|``|`xmatch.com`^`$third-party|
|2011-01-28 Fri        |アクセス解析スクリプトをブロック（Block analytics scripts.）<br />● `|``|`woopieapi.com/js/wa/|
|2011-01-28 Fri        |広告スクリプトをブロック（Block AD scripts.）<br />● `|``|`woopieapi.com/ad/|
|2011-01-28 Fri        |フランス語圏で使われている traffiliate.com へアクセスしたりする無用なスクリプトをブロックするルールをパラノイド・フィルタに追加（Block suspicious scripts, which generates traffiliate.com, analytics and more..added to paranoid.）<br />● `|``|`0pb.org`^`|
|2011-01-28 Fri        |yieldmanager.com や adnxs.com へのスクリプトを生成するスクリプトをブロック（Block useless script generators which lead to yieldmanager.com , adnxs.com:.）<br />● `|``|`traffiliate.com`^`$third-party|
|2011-01-28 Fri        |アクセス解析スクリプトをブロック<br />● `|``|`analytics.hosting24.com`^`|
|2011-01-28 Fri        |eulerian.com の Eulerian Analytics をブロック（Block Eulerian Analytics by eulerian.com.）<br />● /ea.js<br />● `|``|`eulerian.|
|2011-01-28 Fri        |RapLeaf のような分類コードを使うリターゲティング広告スクリプトをブロック（Block Personalized Retargot ADs.）<br />● `|``|`mythings.com`^`$third-party|
|2011-01-28 Fri        |アクセス解析をブロック（Block analytics.）<br />● `|``|`wysistat.com`^`$third-party|
|2011-01-27 Thu        |広告付きオートコンプリート検索をブロック（Block auto-complete search scripts with AD.）<br />● `|``|`predictad.com`^`$third-party|
|2011-01-27 Thu        |広告付き検索 predictad.com のエイリアス・ドメインをブロック（Block an alias domain of predictad.com, which offers autocomplete search with AD.）<br />● `|``|`hikiwake.com`^`|
|2011-01-27 Thu        |サードパーティのアダルト・アフィリエイトをブロック（Block third-party adult affiliates.）<br />● `|``|`dxlive.com`^`$third-party|
|2011-01-26 Wed        |アダルト広告をブロック（Block adult ADs）<br />● `|``|`livejasmin.com/freechat/|
|2011-01-26 Wed        |サードパーティのアダルト向けアフィリエイトをブロック（Block third-party adult affiliates.）<br />● `|``|`awempire.com`^`$third-party|
|2011-01-26 Wed        |1x1トラッキング画像をブロック（Block 1x1 image tracker for analytics.）<br />● /pixel?id=|
|2011-01-26 Wed        |リターゲティング広告スクリプトをブロック（Block re-targeting AD scripts.）<br />● `|``|`email-match.com`^`$third-party|
|2011-01-26 Wed        |広告スクリプトと 0x0 画像をブロック（Block AD script and 0x0 image.）<br />● `|``|`advertstream.com`^`$third-party|
|2011-01-26 Wed        |[評判が悪く](http://www.mywot.com/en/scorecard/comclick.com)、[ブラックリストに載っている](http://www.robtex.com/dns/comclick.com.html#blacklists) Hi-Media グループの広告・トラッキングスクリプトをブロック（Block AD and tracking script with too bad reputation.）<br />● `|``|`comclick.com`^`|
|2011-01-26 Wed        |アクセス解析と広告のスクリプトをブロック（Block analytics and AD scripts.）<br />● `|``|`kakaku.com/script/analytics/<br />● `|``|`kakaku.com/script/kakakuad/|
|2011-01-26 Wed        |トラッキング画像をブロック（Block tracking images.）<br />● `|``|`thatsping.com`^`$third-party|
|2011-01-25 Tue        |アフィリエイト・リンクを非表示<br />● `#``#`a[href`*`="bidders.co.jp/aff/"]|
|2011-01-25 Tue        |静的なＰＲリンクを非表示（Hide static PR links.）<br />● atmarkit.co.jp`#``#`.pr-l|
|2011-01-25 Tue        |コンテンツと無関係な商品販売促進スクリプトとビーコンをブロック（Block content-irrelevant shopping recommendation scripts.）<br />● `|``|`mybuys.com`^`$third-party|
|2011-01-25 Tue        |アクセス解析をブロック（Block analytics.）<br />● `|``|`visistat.com`^`$third-party|
|2011-01-25 Tue        |Omniture の広告付きサイト内検索ボックスをブロック（Block search box scripts including text-based ADs by Omniture.）<br />● `|``|`atomz.com`^`$third-party|
|2011-01-25 Tue        |ビーコン？1x1画像をブロック（Block beacon? 1x1 images.）<br />● `|``|`nakanohito.jp/ap/<br />● `|``|`bsap.nakanohito.jp`^`<br />● `|``|`**b`*`.**nakanohito.jp`^`$script -> `|``|`nakanohito.jp**/b1/**|
|2011-01-24 Mon        |Flashプレーヤーない広告をブロック（Block ADs in the flash player.）<br />● /adPlayer.|
|2011-01-24 Mon        |video.fc2.com での誤作動（ブロック要素の不適切な命名が原因...orz）に対応（Added exception to avoid false positive with "content\_ad\_head" reported by **@resubew**.）<br />● `#``#``*`[id`*`="`_`ad`_`"] -> ~video.fc2.com`#``#``*`[id`*`="`_`ad`_`"]|
|2011-01-24 Mon        |静的な広告リンクを非表示（Hide static AD links.）<br />● `#``#`a[href`*`="?adid="]|
|2011-01-24 Mon        |ブロック条件を微調整（Adjusted blocking path reported by **A&G** via Blog.）<br />● `|``|`zenback.jp`^`$third-party -> `|``|`zenback.jp`^`**`*`tracking.**$third-party|
|2011-01-24 Mon        |Typo を修正（Fixed typo reported by **[PAPAパラダイス](http://politi.cz.cc/)**）<br />● `#``#`a[href**=`*`**"xtendmedia.com/clk?"] -> `#``#`a[href**`*`=**"xtendmedia.com/clk?"]|
|2011-01-23 Sun        |MSN のコンテンツ無関係な広告を非表示（Hide other MSN irrelevant static ADs.）<br />● jp.msn.com`#``#`.kanrenBox|
|2011-01-22 Sat        |Omniture 関連？スクリプトをブロック（Block Omniture? scripts.）<br />● `|``|`aolcdn.com/omniunih`_`$script|
|2011-01-22 Sat        |アクセス解析用の静的リンクを非表示（Hide static analytics links reported by **@resubew**.）<br />● `#``#`a[href`*`="//acnt.biz/ac."]|
|2011-01-21 Fri        |Google Analytics スクリプトを生成するスクリプトをブロック（Block Google Analytics scirpt generator.）<br />● `|``|`gigafree.net/ga.$script|
|2011-01-21 Fri        |広告をブロック（Block generic ADs.）<br />● /ad/preview/`*`|
|2011-01-21 Fri        |広告を非表示（Hide irrelevant shopping ADs.）<br />● pcworld.com`#``#``#`shoppingMod<br />● pcworld.com`#``#`.storyList<br />● pcworld.com`#``#`div[id$="Ad"]<br />● pcworld.com`#``#`div[id$="Ads"]<br />● pcworld.com`#``#`div[class$="Ad"]<br />● pcworld.com`#``#`div[class$="Ads"]|
|2011-01-21 Fri        |汎用の非表示ルールを追加（Hide generic ADs.）<br />● `#``#``#`textAds<br />● `#``#``#`topAd<br />● `#``#``#`topAds<br />● `#``#`.textAd<br />● `#``#`.textAds<br />● `#``#`.topAd<br />● `#``#`.topAds<br />● `#``#`.leaderboardAd<br />● `#``#`.showcaseAd<br />● `#``#`.spotlightAd|
|2011-01-20 Thu        |Flash ゲーム等で使われる広告をブロック（Block flash gaming ADs.）<br />● `|``|`cpmstar.com`^`$third-party<br />● `|``|`mochiads.com`^`$third-party|
|2011-01-20 Thu        |キャンペーン・バナー広告をブロック（Block campaign banners.）<br />● /camp`_`banner/bnr`_`|
|2011-01-20 Thu        |アフィリエイト広告をブロック・非表示（Block and hide affiliate stuff.）<br />● ?`*`affid=<br />● `#``#`a[href`*`="?affid="]|
|2011-01-20 Thu        |iframe 広告をブロック（Block AD iframes.）<br />● `|``|`xtendmedia.com`^`$third-party<br />静的広告リンクを非表示（Hide static AD links.）<br />● `#``#`a[href`*`="xtendmedia.com/clk?"]|
|2011-01-20 Thu        |広告リンクを非表示（Hide AD links.）<br />● `#``#`a[href`*`="adsmarket.com/click/"]|
|2011-01-20 Thu        |サードパーティ広告をブロック（Block third-party ADs.）<br />● `|``|`reduxmedia.com`^`$third-party|
|2011-01-19 Wed        |広告リンクを非表示（Hide ADs.）<br />● `#``#`a[href`*`="/speedclicks/"]|
|2011-01-19 Wed        |静的なアフィリエイト・リンクを非表示（Hide affiliate links.）<br />● `#``#`a[href`*`="dlsite.com/dlaf/=/link/"]|
|2011-01-19 Wed        |プロモーション・リンクを非表示したあとの空ボックスも非表示（Hide a PR box.）<br />● zai.diamond.jp`#``#`.pickup|
|2011-01-18 Tue        |あまり意味のない検索フロートをブロック（Block annoying RE-search floats reported by **id:tanahata**.）<br />参考１：[livedoor blogに出てくる邪魔な「さらに検索する」を消すCommentsAdd Star - 隠れん坊将軍の隠れ蓑](http://d.hatena.ne.jp/Falky/20090901/1251782496)<br />参考２：[「さらに検索する」を消す Adblock Plus フィルタ | すぐへこたれるこじょblog](http://cojocco.blog113.fc2.com/blog-entry-25.html)<br />● `|``|`excite.co.jp/jp/succession/front/scroll.$script<br />● `|``|`search.livedoor.com/research/<br />● `|``|`livedoor.jp/js`*`/research`_`$script<br />● `|``|`livedoor.jp/js/blog`_`search`_`frame.$script<br />● `|``|`seesaa.jp/js/trace`_`searcher.$script<br />● `|``|`so-net.ne.jp/search/javascripts/research/|
|2011-01-17 Mon        |条件を微調整（Adjusted condition.）<br />● `|``|`**js`*`.**infoseek.co.jp/bin/ -> `|``|`infoseek.co.jp/bin/|
|2011-01-17 Mon        |広告スクリプトをブロック（Block an AD scirpt.）<br />● /show`_`ads`_`impl.|
|2011-01-17 Mon        |アニメ－ションGIF を非表示（Hide a promoting animation gif.）<br />● diamond.jp`#``#`a[href`*`="diamond.ne.jp/?banner`_`id="]|
|2011-01-17 Mon        |ＰＲボックスを非表示（Hide PR box.）<br />● diamond.jp`#``#``#`special-underline<br />● diamond.jp`#``#``#`special-upperline<br />● diamond.jp`#``#``#`sptopics|
|2011-01-17 Mon        |ヘッダー部の広告バナーをブロックし、その不随テキストを非表示（Block a header AD and hide a following text AD. Thanks **id:tanahata** for reporting.）<br />● `|``|`pya.cc/banner/bb`_`<br />● pya.cc`#``#`.tk|
|2011-01-17 Mon        |広告を含めた配信システム MarketGid （ロシア系？）とそのエイリアスをブロック（Block "MarketGid" Ad distribution domains and aliases.）<br />● `|``|`mgid.com`^`$third-party<br />● `|``|`marketgid.com`^`$third-party<br />● `|``|`marketgid.info`^`$third-party<br />● `|``|`marketgid.ru`^`$third-party<br />● `|``|`dt00.net`^`<br />● `|``|`dt03.net`^`<br />● `|``|`dt07.net`^`<br />● `|``|`dt08.net`^`|
|2011-01-17 Mon        |無用な外部リンクを非表示（Block unwanted outer links.）<br />● download.hr`#``#`a[href`*`="myotherdrive.com/dyn/file/"]|
|2011-01-16 Sun        |モバイル広告をブロックしたつもり。実機で検証してないので報告してもらえると助かります（Block mobile ADs.）<br />● `|``|`admob.com`^`$third-party<br />● `|``|`ad-maker.info`^`|
|2011-01-16 Sun        |広告ボックスを非表示（Hide AD box.）<br />● slideshare.net`#``#`.medRecBottom2|
|2011-01-15 Sat        |広告バナー生成スクリプトをブロック（Block banner generating scripts.）<br />● `|``|`nasads.com`^`|
|2011-01-15 Sat        |広告、Omniture、無関係のショッピング広告のそれぞれ iframe をブロック（Block AD, Omniture and irrelevant shopping iframes.）<br />● `|``|`joinsmsn.com/common/ui/ad/<br />● `|``|`joinsmsn.com/common/omniture/<br />● `|``|`joinsmsn.com/sbox/|
|2011-01-15 Sat        |広告配信サーバーをブロック（Block AD server reported by **@resubew**.）<br />● `|``|`adp.joins.com`^`|
|2011-01-15 Sat        |韓国系の広告システム？のスクリプトと iframe をブロック（Block Korean? AD scripts and iframe.）<br />● /event.ems/`*`<br />● /event`_`call.htm?|
|2011-01-15 Sat        |記事連動型ショッピング広告を非表示（Hide static shopping links）<br />● `#``#`a[href`*`="partner.become.co.jp/rd"]<br />● livedoor.com`#``#``#`become|
|2011-01-15 Sat        |アフィリエイト・リンクを非表示（Hide affiliate links.）<br />● `#``#`a[href`*`="/A-affiliate2/"]|
|2011-01-15 Sat        |広告ボックスを非表示（Hide AD boxes.）<br />● `#``#``*`[id`^`="adBox"]<br />● `#``#``*`[class`^`="adBox"]|
|2011-01-15 Sat        |広告をブロック（Block AD related stuff.）<br />● `|``|`adserving.|
|2011-01-15 Sat        |サードパーティ広告スクリプトをブロック（Block third-party AD scripts.）<br />● `|``|`cpxinteractive.com`^`$third-party|
|2011-01-14 Fri        |livedoor.com の iframe 広告をブロック（Block livedoor.com iframe ADs.）<br />● /A-affiliate2/`*`|
|2011-01-14 Fri        |広告関連をブロック（Block an AD related stuff.）<br />● `|``|`aolcdn.com/ads/|
|2011-01-14 Fri        |広告パラメータが付いたリンクをブロック（Hide AD links.）<br />● `#``#`a[href`*`="&ad="]<br />● `#``#`a[href`*`="?ad="]<br />● `#``#`a[href`*`="utm`_`source=ad"]|
|2011-01-13 Thu        |バナー広告をブロック（Block third party banners.）<br />● `*`/banner140.$third-party|
|2011-01-12 Wed        |広告を非表示（Hide PRs.）<br />● tbs.co.jp`#``#``*`[id`^`="banner-"]<br />● tbs.co.jp`#``#``#`promotion|
|2011-01-12 Wed        |サードパーティの広告をブロック（Block third party ADs.）<br />● `|``|`chobirich.com`^`$third-party<br />● `|``|`ecnavi.jp/campaign/$third-party|
|2011-01-12 Wed        |広告 iframe とビーコンを生成するスクリプトをブロック（Added an AD iframe and beacon blocker.）<br />● `|``|`yahoo.co.jp/js/sq.$script<br />● `|``|`yahoo.co.jp/js/no.$script|
|2011-01-12 Wed        |アクセス解析用パラメータ付きの 1x1 画像をブロック（Block 1x1 analytics with parameters）<br />● `|``|`yimg.com`^``*`/js/geov3.$script<br />● `|``|`yahoo.co.jp/js/geov2.$scirpt|
|2011-01-11 Tue        |Overture をブロック（Block Overture.）<br />● `_`overture`_`<br />広告を非表示（Hide ADs.）<br />● `#``#`.ad`_`rectangle<br />● `#``#`.ad`_`square<br />● `#``#`.ad`_`special`_`badge<br />● `#``#`.ad`_`left<br />● `#``#`.ad`_`right<br />● `#``#`.ad`_`textlink<br />● `#``#`.ad`_`textlink`_`box|
|2011-01-11 Tue        |２回目以降に拡大イメージが表示されない問題を回避（Avoid false positive when enlarge image more than twice; Thanx for reporting **@Resubew** ）<br />● `|``|`dmm.co.jp`^`$third-party -> `|``|`dmm.co.jp`^`$**domain=~dmm.co.jp`|`~dmm.com**|
|2011-01-11 Tue        |AOL系のトラッキングスクリプトをブロック（Block tracking scirpt.）<br />● `|``|`aolcdn.com/js/mg2.$script|
|2011-01-11 Tue        |非表示要素フィルタを追加（Hide ADs）<br />● `#``#``#`overture`_`cm<br />● `#``#`.ad300<br />● `#``#`.ad728<br />● `#``#`.adText<br />● excite.co.jp`#``#``#`amazonPickup<br />● excite.co.jp`#``#``#`season-keywords<br />● excite.co.jp`#``#`a[href`*`="&target=ss"]<br />● `#``#`.advert（Thanx for reporting **@Resubew** ）|
|2011-01-10 Mon        |**パラノイド\*フィルタでニコ動の時報をブロック（Block TIME TONE event in the paranoid filter.）**<br />● `|``|`nicovideo.jp/api/getmarquee?|
|2011-01-09 Sun        |**パラノイド\*フィルタでニコニコ市場の広告をブロック（Hide static ADs in the paranoid filter.）**<br />● nicovideo.jp`#``#``#`ichiba`_`placeholder<br />● nicovideo.jp`#``#``#`ichiba`_`placeholder + div|
|2011-01-09 Sun        |tabelog.com の iframe 広告等で使われるバリエーションを追加（Block variant AD.）<br />● `*`/google`_`afc.|
|2011-01-08 Sat        |重複しているルールを消した（Eliminated a duplicated blocker.）<br />● ~~`*`/ad/adsense`_`~~|
|2011-01-07 Fri        |Seevolution のヒートマップ等アクセス解析をブロック（Block analytics by Seevolution）<br />● `|``|`svlu.net`^`|
|2011-01-06 Thu        |広告 iframe をブロック（Block an AD iframe.）<br />● `*`/listingplus/|
|2011-01-06 Thu        |広告リンクを消す（Eliminate AD links）<br />● `#``#`a[href`*`="/ADCLICK/"]|
|2011-01-06 Thu        |広告スクリプトをブロック（Block an AD script.）<br />● `|``|`match.doko.jp`^`|
|2011-01-06 Thu        |ＰＲリンクを消す（Eliminate a PR redirector.）<br />● `#``#`a[href`*`="//searchpartner.jp/"]|
|2011-01-06 Thu        |New York Times の追跡スクリプトをブロック（Block The New York Times tracking.）<br />● `*`/js/app/analytics/|
|2011-01-05 Wed        |[WOT](http://www.mywot.com/en/scorecard/yadro.ru) と [SiteAdvisor](http://www.siteadvisor.com/sites/yadro.ru/msgpage) で評判が悪いドメインをブロック（Block too bad reputation by [WOT](http://www.mywot.com/en/scorecard/yadro.ru) and [SiteAdvisor](http://www.siteadvisor.com/sites/yadro.ru/msgpage)）<br />● `|``|`yadro.ru`^`|
|2011-01-04 Tue        |広告をブロック（Block Generic ADs.）<br />● `*`/advert/|
|2011-01-04 Tue        |検索結果上部に表示される「Google プロモーション」を消す（Eliminate a Google Promotion box on the top of Google Search result.）<br />● www.google.com,www.google.co.jp`#``#``#`wmxmsg|
|2011-01-04 Tue        |mapion.co.jp の広告ブロックを追加。誤作動した非表示要素フィルタに例外を追加（Block a top banner blocker. Added an exception to element hiding filter to avoid false positive, reported by **id:tanahata**.）<br />● mapion.co.jp`#``#``#`adTop<br />● ~justin.tv,~rocketnews24.com`#``#`.ad -> ~justin.tv,**~mapion.co.jp,**~rocketnews24.com`#``#`.ad<br />● `|``|`mapion.co.jp`^``*`/ad/<br />● `*`/OvertureSS.|
|2011-01-03 Mon        |コンテンツと関係ない楽天ショッピングサイト等へのリンクをブロック（Eliminate delusive Rakuten links.）<br />● `#``#`a[href`*`="//rd.rakuten.co.jp/s/?"]|
|2011-01-02 Sun        |アクセス解析スクリプトをブロック（Block analytics scripts.）<br />● `|``|`histats.com`^`$third-party|
|2011-01-02 Sun        |アクセス解析スクリプトや 1x1 画像をブロック（Block analytics script and 1x1 image.）<br />● `|``|`alexametrics.com`^`$third-party|
|2011-01-02 Sun        |アフィリエイトやバナー広告をブロック（Block affiliate something, banner ADs and its supplier.）<br />● `*`/affiliate/<br />● `*`/affiliates/<br />● `*`/get`_`banner.<br />● `*`/get`_`banner/<br />● `|``|`www.co.cc`^`$third-party|
|2011-01-02 Sun        |広告バナーをブロック（Block AD banner.）<br />● twitteranalyzer.com`#``#``#`BannerHolder|
|2011-01-02 Sun        |トラッキングスクリプト等をブロック（Block tracking scripts and so forth used in msn related web sites, reported by **izumi**.）<br />● `|``|`g.msn.com`^`<br />● `|``|`data1.jp.msn.com`^`|
|2011-01-02 Sun        |広告スクリプトをブロック（Block an AD script used in msn related web sites, reported by **izumi**.）<br />● `|``|`ads1.jp.msn.com`^`|
|2011-01-02 Sun        |adListing のバリエーションを追加（Added missing "adListing" blockers reported by **izumi**.）<br />● `*`/adListings-<br />● `*`/adListings.<br />● `*`/adListings/<br />● `*`/adListings`_`|
|2011-01-01 Sat        |1x1画像をブロック（Block 1x1 image, probably tracking beacon.）<br />● `|``|`img.com.com/b.$image<br />● `|``|`adlog.com.com`^`|

  * [今月の更新履歴（ChangeLog of the month）](https://github.com/k2jp/abp-japanese-filters/wiki/FilterChangeLog)
  * [その他、更新履歴等（Other changelog, etc）](https://github.com/k2jp/abp-japanese-filters/wiki)

ここ（Wiki）にコメントしても最下部までのスクロールが遠すぎて<font color='red'>気付けません</font><br /> -> 代わりに **[Issue](https://code.google.com/p/adblock-plus-japanese-filter/issues/list)** を使ってください
