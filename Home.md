Welcome to the Inti-Demostration wiki!
まずは、最初のページから作成するべきでしょう。
左上から
　　タイトル　今はいい加減です。基板に名前が書いてあるので、その写真を使っています。
　　説明     今はピンク色の枠に書かれた説明文です。アイコンなどの上にカーソルが乗ると説明を表示しています
　　汎用枠   今は Signin のボタンと言語設定のボタンがあります。 Signin はサインインの後、サインインユーザー名表示とサインアウト
　　　　　　　ボタンの表示に変えるべきです。　更に、装置名称の登録ボタン（登録ページかポップアップを含む）が必要です。

左のメーター　見たままなので、説明は不要だと思います。表示以外に機能はありません

アイコン　左上から
　　家のアイコン   これは、厄介なので後回しと思っています。
                  装置内に家庭内のAC電力線、普通の電気の線ですね、その線を媒体とした通信装置が内臓されています。
                  装置とは別に、リモートのスイッチやインテリジェントの赤外線装置、接点入力装置のオプションを配置し
                  本装置から遠隔操作や入力を行います。
　　プラグのアイコン 商用電力の入り口を意味しています。商用電力に接続されているかどうかの表示も兼ねたいと思っています
　　信号機のアイコン インバーターで作られたAC電力や、商用電力の切り替え装置を現しています。
                    電力をどこからどこへ繋ぐのか、切り替えるのか、切り替えのタイミングはどうするのか、等を設定します
　　コンセントのアイコン
                   ２時側の出力を現しています。２時側は商用電力と独立したコンセントで、時には商用電力に接続
                   時にはインバーターの電力に接続されます。
                   ここでの設定は、インバーターに接続されているときの電圧や周波数、商用電力との同期などですので
                   設定内容はインバーターと重複するため、切り替え画面はインバーターと同一です。
  太陽電池のアイコン
                   太陽電池の設定です。使用する太陽電池の仕様を設定します
  地球のアイコン
                   ネットワークを表しています。
                   通常のOS設定と同じではなく、ルーターと同じと考えてください。LANの設定では、LANに接続する設定と
                   PPPoE でプロバイダに接続する設定が必要です。
                  Wifi は Wifi ルーターに接続する設定と、自らが Wifi ルーターとなる設定の両方は必要です。
                   その他、DHCP,DNSは普通です。　ちなみに、LANとWifiは内部でブリッジしています

真ん中の段のアイコン左から（この段のアイコンは、装置内部を表しているつもりです　ちなみに、上段の信号機のアイコンも内部ですがうまく
                          配置できていません・・少し下げて内部っぽくしていますが・・）

　　USB のアイコン  本装置には４つのUSBコネクタがあります。USBとして使用できますが、本来の目的はUSB充電です。
                  ４つのUSB充電器のON/OFFをコントロールするための画面に切り替えるアイコンです。
　　ガソリンスタンドのアイコン
                  充電器を表しています。　商用電力から電池をじゅうでんします。
    電池のアイコン  電池のアイコンは少し特別で、アイコンをメーターとして機能させたいと思っています。
                   電池残量を表していただきたい。　ですので、アイコンも大きめに表示したい
                   本装置は内臓のリチューム電池以外の電池にも対応するため、電池の設定も必要になります。
   インバーター     アイコンが思いつかなくて、文字でかいています。　インバーターの設定です。
                   上段のコンセントアイコン、２時側出力と同じページに移動します
   太陽のアイコン   これも、意味が違うと思いますが、太陽光発電充電器（MPPT充電器）のアイコンです



下の段　左から
   ！看板のアイコン 装置内特別な項目設定用アイコンで、本来、メンテナンス用です。
                   今は、いきなりA/D調整の画面に移動しますが、このアイコンで３項目のページに移動したいと考えています
                   １、ユーザー登録、ユーザーは３種類、管理者、操作できるユーザー、何もできない、見るだけのユーザー
                       ちなみに、ユーザーで無い方はサインインできないので、ページ切り替えができません
                   ２、モニター　
                         モニター画面は、インバーター、充電器、電力切替え装置、太陽光発電充電器、その他
                         各装置のモニタ画面です、当然各装置の切り替えも必要になります
                         モニタは、xmlデータを読み込み、表示します　XMLデータは末尾に例を書きます
                    ３．A/D誤差調整画面　今の画面です　A/Dの誤差調整のため、ゲイン、オフセットを調整します

  データーベース　　本装置は、測定内容、動作指示をデーターベースを解して行います
                  デフォルトは、装置内データーベース（SQLite3)を使用しますが、外部サーバーのデータベース
                   MySQL,PostgraSQL も使用可能で、サーバーアドレス、ユーザー名、パスワードの設定と
                   データベース作成ボタン、接続、切断ボタンが必要になります。

　　一番右のアイコン これは意味が解らないと思いますが、やけくそで貼り付けたアイコンで、スケジュールを表しています
                   見てもらえると解ると思いますので、説明は省きます


線　　　青い線は電力の流れを表しています。青で動いている線は電力が流れている事を表しています。灰色で止まって
       いる線は電気が来ていない事を表しています。　＞　模様の線は直流です。　/模様は交流を表しています。
       家のアイコンとプラグのアイコンは通信可能を表していて、通信不可の場合は灰色で止まった線が欲しいと思います
       地球との線は、ネットワークが設定、接続されている事を表していますが、Wifi、Lanをどう表現するか、考える必要があります
       データーベースとの間で回っているのは、データベース使用可能の意味です
       スケジュールの横で回っているのは、スケジュールが設定されて、スケジュールに従って動作中でsることを表しています。


ログ　　　　ログのエリアは、通常は小さく、簡単なログが数行表示されており、ログエリアをクリックすると、大きな画面となり
           ログが見れます（今は場所だけですが）


フッター　　たぶん、コピーライトとか、書くべきかなと思って付けてあります。



データ読み取りのxmlサンプル　ちなみにまだコマンドが全部揃ってないので、まだまだ増えます

<?xml version="1.0" encoding="UTF-8" ?>
<!-- Begin -->
<Inti_Information>
    <Item Name="Inverter">
        <DescriptionOfItem Name="DC-AC Inverter"/>
        <Section Name="ISTAT">
            <DescriptionOfSection Name="State of Inverter"/>
            <Type>
                <Description>State of Inverter</Description>
                <Value kind="String">OFF</Value>
            </Type>
        </Section>
        <Section Name="IMON">
            <DescriptionOfSection Name="Monitoring"/>
            <Type Name="AC-1">
                <Description>Generated voltage of Output-AC</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="AC-2">
                <Description>Generated current of Output-AC</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
            <Type Name="BAT-1">
                <Description>Battery charging voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="BAT-2">
                <Description>Battery charging current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
            <Type Name="HV-1">
                <Description>Generated voltage of HighVoltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
        </Section>
        <Section Name="IPRM">
            <DescriptionOfSection Name="A/D-Parameter"/>
            <Type Name="AC-V-1">
                <Description>Output-AC-Gain of voltage</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="AC-V-2">
                <Description>Output-AC-Offset of voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
            <Type Name="AC-I-1">
                <Description>Output-AC-Gain of Current</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="AC-I-2">
                <Description>Output-AC-Offset of Current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
            <Type Name="BAT-V-1">
                <Description>Battery-Gain of voltage</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="BAT-V-2">
                <Description>Battery-Offset of voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
            <Type Name="BAT-I-1">
                <Description>Battery-Gain of Current</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="BAT-I-2">
                <Description>Battery-Offset of Current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
            <Type Name="HV-1">
                <Description>Clrcuit-Gain of voltage</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="HV-2">
                <Description>Clrcuit-Offset of voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
        </Section>
        <Section Name="IOPS">
            <DescriptionOfSection Name="Output setting"/>
            <Type Name="VOLT-1">
                <Description>SetAC OutputVoltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="FRQ-1">
                <Description>SetAC OutputFrequency</Description>
                <Value kind="Numerical">0</Value>
                <Unit>Hz</Unit>
            </Type>
            <Type Name="CUR-1">
                <Description>SetAC OutputCurrent</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
            <Type Name="WNING-1">
                <Description>SetAC Warning</Description>
                <Value kind="Numerical">0</Value>
                <Unit>warning</Unit>
            </Type>
        </Section>
        <Section Name="ILMT">
            <DescriptionOfSection Name="Each limit indication"/>
            <Type Name="AC-1">
                <Description>AC-Limit of Maximum Voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="HV-1">
                <Description>HV-Limit of Maximum Voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
        </Section>
        <Section Name="IBTSPC">
            <DescriptionOfSection Name="Specified battery specifications"/>
            <Type Name="1">
                <Description>Maximun Voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="2">
                <Description>Upper Voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="3">
                <Description>Lower Voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="4">
                <Description>Minimum Voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="5">
                <Description>Maximun current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
        </Section>
        <Section Name="ISYNC">
            <DescriptionOfSection Name="INV & AC synchronization"/>
        </Section>
    </Item>
    <Item Name="charger">
        <DescriptionOfItem Name="Battery Charger"/>
        <Section Name="CSTAT">
            <DescriptionOfSection Name="State of controller"/>
            <Type>
                <Description>State of Charger</Description>
                <Value kind="String">OFF</Value>
            </Type>
        </Section>
        <Section Name="CMON">
            <DescriptionOfSection Name="Monitoring"/>
            <Type Name="BAT-1">
                <Description>Battery charging voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="BAT-1">
                <Description>Battery charging current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
        </Section>
        <Section Name="CPRM">
            <DescriptionOfSection Name="A/D-Parameter"/>
            <Type Name="BAT-V-1">
                <Description>Battery-Gain of voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="BAT-V-2">
                <Description>Battery-Offset of voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
            <Type Name="BAT-I-1">
                <Description>Battery-Gain of current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="BAT-I-2">
                <Description>Battery-Offset of current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
        </Section>
        <Section Name="CCHC">
            <DescriptionOfSection Name="Charge switch"/>
        </Section>
        <Section Name="CFLT">
            <DescriptionOfSection Name="Floating charge"/>
        </Section>
        <Section Name="CBTSPC">
            <DescriptionOfSection Name="Specified battery specifications"/>
            <Type Name="1">
                <Description>Maximun Voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="2">
                <Description>Upper Voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="3">
                <Description>Lower Voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="4">
                <Description>Minimum Voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="5">
                <Description>Maximun current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
        </Section>
    </Item>
    <Item Name="mppt">
        <DescriptionOfItem Name="Solar Power MPPT charge controller"/>
        <Section Name="MSTAT">
            <DescriptionOfSection Name="State of controller"/>
            <Type>
                <Description>State of MPPTcontroller</Description>
                <Value kind="String">OFF</Value>
            </Type>
        </Section>
        <Section Name="MMON">
            <DescriptionOfSection Name="Monitoring"/>
            <Type Name="PV-1">
                <Description>Generated voltage of PV</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="PV-2">
                <Description>Generated current of PV</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
            <Type Name="BAT-1">
                <Description>Battery charging voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="BAT-2">
                <Description>Battery charging current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
            <Type Name="TMP-1">
                <Description>Temperature</Description>
                <Value kind="Numerical">0</Value>
                <Unit>℃</Unit>
            </Type>
            <Type Name="LOAD-1">
                <Description>Load current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
        </Section>
        <Section Name="MPRM">
            <DescriptionOfSection Name="A/D-Parameter"/>
            <Type Name="PV-V-1">
                <Description>PV-Gain of voltage</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="PV-V-2">
                <Description>PV-Offset of voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
            <Type Name="PV-I-1">
                <Description>PV-Gain of current</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="PV-I-2">
                <Description>PV-Offset of current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
            <Type Name="BAT-V-1">
                <Description>Battery-Gain of voltage</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="BAT-V-2">
                <Description>Battery-Offset of voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
            <Type Name="BAT-I-1">
                <Description>Battery-Gain of current</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="BAT-I-2">
                <Description>Battery-Offset of current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
            <Type Name="TMP-1">
                <Description>Temperature-Gain</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="TMP-2">
                <Description>Temperature-Offset</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
            <Type Name="LOAD-1">
                <Description>Load-Gain of current</Description>
                <Value kind="Numerical">100</Value>
                <Unit>%</Unit>
            </Type>
            <Type Name="LOAD-2">
                <Description>Load-Offset of current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>digit</Unit>
            </Type>
        </Section>
        <Section Name="MMOD">
            <DescriptionOfSection Name="Specified charger system"/>
        </Section>
        <Section Name="MLOAD">
            <DescriptionOfSection Name="Operation instruction of load"/>
        </Section>
        <Section Name="MLDTIM">
            <DescriptionOfSection Name="Time schedule of load operation"/>
            <Type Name="TIM1-1">
                <Description>Schedule1-Operating time</Description>
                <Value kind="Numerical">0</Value>
                <Unit>s</Unit>
            </Type>
            <Type Name="TIM2-1">
                <Description>Schedule2-Operating time</Description>
                <Value kind="Numerical">0</Value>
                <Unit>s</Unit>
            </Type>
            <Type Name="TIM3-1">
                <Description>Schedule3-Operating time</Description>
                <Value kind="Numerical">0</Value>
                <Unit>s</Unit>
            </Type>
            <Type Name="TIM4-1">
                <Description>Schedule4-Operating time</Description>
                <Value kind="Numerical">0</Value>
                <Unit>s</Unit>
            </Type>
        </Section>
        <Section Name="MLDEXE">
            <DescriptionOfSection Name="Control of the load time schedule"/>
        </Section>
        <Section Name="MBAT">
            <DescriptionOfSection Name="Use battery indication"/>
        </Section>
        <Section Name="MUBAT">
            <DescriptionOfSection Name="Battery type in use"/>
        </Section>
        <Section Name="MBTSPC">
            <DescriptionOfSection Name="Specified battery specifications"/>
            <Type Name="SPEC1-1">
                <Description>Maximum voltage of SPEC1</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC1-2">
                <Description>Upper voltage of SPEC1</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC1-3">
                <Description>Lower voltage of SPEC1</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC1-4">
                <Description>Minimum voltage of SPEC1</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC1-5">
                <Description>Maximun current of SPEC1</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
            <Type Name="SPEC2-1">
                <Description>Maximum voltage of SPEC2</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC2-2">
                <Description>Upper voltage of SPEC2</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC2-3">
                <Description>Lower voltage of SPEC2</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC2-4">
                <Description>Minimum voltage of SPEC2</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC2-5">
                <Description>Maximun current of SPEC2</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
            <Type Name="SPEC3-1">
                <Description>Maximum voltage of SPEC3</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC3-2">
                <Description>Upper voltage of SPEC3</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC3-3">
                <Description>Lower voltage of SPEC3</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC3-4">
                <Description>Minimum voltage of SPEC3</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC3-5">
                <Description>Maximun current of SPEC3</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
            <Type Name="SPEC4-1">
                <Description>Maximum voltage of SPEC4</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC4-2">
                <Description>Upper voltage of SPEC4</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC4-3">
                <Description>Lower voltage of SPEC4</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC4-4">
                <Description>Minimum voltage of SPEC4</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="SPEC4-5">
                <Description>Maximun current of SPEC4</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
        </Section>
        <Section Name="MLMT">
            <DescriptionOfSection Name="Each limit indication"/>
            <Type Name="PV-1">
                <Description>PV-Limit of voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="PV-2">
                <Description>PV-Limit of current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
            <Type Name="BAT-1">
                <Description>Battery-Limit of voltage</Description>
                <Value kind="Numerical">0</Value>
                <Unit>V</Unit>
            </Type>
            <Type Name="BAT-2">
                <Description>Battery-Limit of current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
            <Type Name="LOAD-1">
                <Description>Load-Limit of current</Description>
                <Value kind="Numerical">0</Value>
                <Unit>A</Unit>
            </Type>
        </Section>
        <Section Name="NSR">
            <DescriptionOfSection Name="DataStorage"/>
        </Section>
        <Section Name="SCNEXE">
            <DescriptionOfSection Name="Scan control"/>
        </Section>
    </Item>
</Inti_Information>
<!-- End -->
Understanding!

