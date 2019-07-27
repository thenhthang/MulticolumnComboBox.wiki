Welcome to the MulticolumnComboBox wiki!
[demo](https://ibb.co/WFJVXzS)
[![dXvAC.gif](https://a.imge.to/2019/07/27/dXvAC.gif)](https://imge.to/i/dXvAC)

`public frmMain()`
`{`
            `InitializeComponent();`
            `m_ComboboxTenThuoc = new EasyUMCComboBox()`
            `{`
                `Name = "m_ComboboxTenThuoc",`
                `TabStop = false,`
                `Width = 570,`
                `Visible = false,`
                `Enabled = false,`
                `FormattingEnabled = true,`
                `ImeMode= ImeMode.On,`
                `Height = 24,`
                `Top = comboBoxTenThuoc.Top,`
                `Left = comboBoxTenThuoc.Left,`
                `IntegralHeight = true,`
                `ItemHeight = 16,`
                `Margin = new Padding(3,3,3,3),`
                `Font = new Font("Tahoma",10),`
                `MaxDropDownItems = 8,`
                `MatchingMethod = UMCComboBox.StringMatchingMethod.UseWildcardsStartsWith,`
                `MinLengthTextSearch = 3,`
                `DisplayColumns = "ColName1;ColName2;ColName3;...",`
                `FormatColumns = "string;string;number;...",`
                `SearchColumnName = "ColName1",`
                `RowHeight= 28,`
                `ColWidthsString ="290;140;60;..."`
            `};`
            `m_ComboboxTenThuoc.DataSource = dataTable;`
            `m_ComboboxTenThuoc.DisplayMember = "ColName1";`
            `m_ComboboxTenThuoc.ValueMember = "ColName";`
`}`