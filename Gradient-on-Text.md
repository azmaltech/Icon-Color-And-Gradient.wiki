import UIKit

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        
        // PART 1
        let textGradentView = UIView(frame: CGRect(x: 10, y: 0, width: self.view.frame.width - 20, height: self.view.frame.width/1.5))
        
        self.view.addSubview(textGradentView)
        // Create a gradient layer
        let gradient = CAGradientLayer()
        
        // gradient colors in order which they will visually appear
        gradient.colors = [UIColor.red.cgColor, UIColor.blue.cgColor]
        
        // Gradient from left to right
        gradient.startPoint = CGPoint(x: 0.0, y: 0.5)
        gradient.endPoint = CGPoint(x: 1.0, y: 0.5)
        
        // set the gradient layer to the same size as the view
        gradient.frame = textGradentView.bounds
        // add the gradient layer to the views layer for rendering
        textGradentView.layer.addSublayer(gradient)
        
        
        // PART 2
        // Create a label and add it as a subview
        let label = UILabel(frame: textGradentView.bounds)
        label.text = "Hello World"
        label.font = UIFont.boldSystemFont(ofSize: 30)
        label.textAlignment = .center
        textGradentView.addSubview(label)

        // Tha magic! Set the label as the views mask
        textGradentView.mask = label
//
        
    
    }


}
