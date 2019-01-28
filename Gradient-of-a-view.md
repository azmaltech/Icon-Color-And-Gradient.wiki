     this gradient use in collectionView as second gradient. the image used as collectionView background 

        let ViewForGradient = UIView()

    override func viewDidLoad() {
        super.viewDidLoad()
        
        
        ViewForGradient.frame = CGRect(x: 0, y: 0, width: 200, height: 500)
        self.view.addSubview(ViewForGradient)
        
        let gradient:CAGradientLayer = CAGradientLayer()

        gradient.frame.size = self.ViewForGradient.frame.size
        gradient.colors = [UIColor.green.cgColor,UIColor.red.cgColor] //Or any colors
        self.ViewForGradient.layer.addSublayer(gradient)
      
       }
