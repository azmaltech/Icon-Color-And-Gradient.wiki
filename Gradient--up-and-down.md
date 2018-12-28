        // up and down gradient


 createGradientLayer()

     var gradientLayer: CAGradientLayer!

    func createGradientLayer() {
        gradientLayer = CAGradientLayer()
        
        gradientLayer.frame = self.view.bounds
        
        gradientLayer.colors = [UIColor.red.cgColor, UIColor.yellow.cgColor]
        
        self.view.layer.addSublayer(gradientLayer)
    }




// second way
        let colorTop = UIColor.rgb(178, green: 238, blue: 255).cgColor
        let colorBottom = UIColor.rgb(25, green: 217, blue: 255).cgColor
        
        let gradientLayer = CAGradientLayer()
        gradientLayer.colors = [colorTop, colorBottom]
        gradientLayer.locations = [0.0, 1.0]
        gradientLayer.frame = self.view.bounds
        self.view.layer.addSublayer(gradientLayer)