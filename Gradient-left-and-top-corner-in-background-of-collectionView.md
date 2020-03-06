        private func addBackgroundGradient() {
        let collectionViewBackgroundView = UIView()
        let gradientLayer = CAGradientLayer()
        gradientLayer.frame.size = view.frame.size
        // Start and end for left to right gradient
        gradientLayer.startPoint = CGPoint(x: 0.0, y: 0.0)
        gradientLayer.endPoint = CGPoint(x: 0.1, y: 0.5)
        gradientLayer.colors = [UIColor.blue.cgColor, UIColor.green.cgColor]
        mainCollectionView.backgroundView = collectionViewBackgroundView
        mainCollectionView.backgroundView?.layer.addSublayer(gradientLayer)
       }