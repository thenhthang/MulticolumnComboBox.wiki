Welcome to the MulticolumnComboBox wiki!
[demo](https://ibb.co/WFJVXzS)
[![dXvAC.gif](https://a.imge.to/2019/07/27/dXvAC.gif)](https://imge.to/i/dXvAC)
`public frmBANT(UserInfo _user)
        {
            InitializeComponent();

            user = _user;
            m_ComboboxTenThuoc = new EasyUMCComboBox()
            {
                Name = "m_ComboboxTenThuoc",
                TabStop = false,
                Width = 570,
                Visible = false,
                Enabled = false,
                FormattingEnabled = true,
                ImeMode= ImeMode.On,
                Height = 24,
                Top = comboBoxTenThuoc.Top,
                Left = comboBoxTenThuoc.Left,
                IntegralHeight = true,
                ItemHeight = 16,
                Margin = new Padding(3,3,3,3),
                Font = new Font("Tahoma",10),
                MaxDropDownItems = 8,
                MatchingMethod = UMCComboBox.StringMatchingMethod.UseWildcardsStartsWith,
                MinLengthTextSearch = 3,
                DisplayColumns = "TenThuoc2;tenhc;dongia;_slton",
                FormatColumns = "string;string;string;number",
                SearchColumnName = "TenThuoc2",
                RowHeight= 28,
                ColWidthsString ="290;140;60;50"
            };
           // this.tabBa_Thuoc.Controls.Add(m_ComboboxTenThuoc);
            groupBoxToaThuoc.Controls.Add(m_ComboboxTenThuoc);
            m_ComboboxTenThuoc.BringToFront();
            
            m_ComboboxTenThuoc.Validating += new CancelEventHandler(m_ComboboxTenThuoc_Validating);
            m_ComboboxTenThuoc.KeyPress += new KeyPressEventHandler(m_ComboboxTenThuoc_KeyPress);
        }`